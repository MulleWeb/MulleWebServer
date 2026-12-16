# MulleWebServer Library Documentation for AI
<!-- Keywords: objc, http, server, handler, routing, json, manager -->
## 1. Introduction & Purpose

**MulleWebServer** is a small, experimental web server library for
`mulle-objc`, written on top of the
[MulleCivetWeb](https://github.com/MulleWeb/MulleCivetWeb) HTTP server.

It provides two things that are not in `MulleCivetWeb` itself:

1. **A request routing/dispatch layer** (`MulleWebHandler`, `MulleWebHandlerManager`)
   that splits incoming requests by their URL path components and forwards them
   to per-key handler objects. Any plain `NSObject` can act as a handler, and
   will simply be served as a streaming JSON response.
2. **An OS logging bridge** (`MulleCivetWebServer( OS)`) that ties
   `MulleCivetWebServer` to the MulleObjCOSFoundation logging machinery
   (`NSLogArguments`).

The library ties `MulleCivetWebServer` to `MulleObjCOSFoundation` to gain
logging functionality. It does **not** re-implement the HTTP server itself; the
actual socket handling, threading, request parsing and response generation are
provided by the dependency `MulleCivetWeb`. The public entry point is the
umbrella header `MulleWebServer.h`.

## 2. Key Concepts & Design Philosophy

- **Delegation, not subclassing:** Applications implement
  `MulleCivetWebRequestHandler` (from `MulleCivetWeb`) or `MulleWebHandler` and
  register them with a `MulleCivetWebServer` instance; there is no
  `MulleWebServer` subclass. `MulleWebHandlerManager` is a ready-made
  `MulleCivetWebRequestHandler` that dispatches to sub-handlers.
- **Path-component dispatch:** `MulleWebHandlerManager` walks the request URL's
  `pathComponents`; the first non-empty component is used as the key to look up
  a handler in an internal map. Optionally (`isKeyValueCodingEnabled`), the
  *whole* path is traversed component-by-component via KVC-style
  `handlerForKey:` lookups on the current handler, allowing nested handler
  trees.
- **Any object can serve itself:** The `NSObject( MulleWebHandler)` category
  means any object that responds to `mullePrintJSONToStream:` (i.e. implements
  `MulleObjCPropertyListPrinting`, used by plist/JSON objects) can be plugged in
  as a handler and is streamed back as `application/json` for `GET` requests.
  No wrapper class needed.
- **Streaming responses:** The default `NSObject` handler streams the JSON
  payload through a buffered output stream in chunked transfer encoding, so
  very large responses have low latency and low memory footprint.
- **Thread safety via explicit locking:** The manager serves multiple threads,
  so all map access is guarded by an internal `NSRecursiveLock`; methods marked
  `MULLE_OBJC_THREADSAFE_METHOD` are callable from any thread.
- **No blocks:** In keeping with Mulle conventions, no `^` blocks are used;
  routing is done entirely via protocol methods and object registration.

## 3. Core API & Data Structures

All signatures below are copied verbatim from the public headers in `src/`.

### 3.1. `MulleWebServer.h`

This is the umbrella header. It imports `MulleWebHandler.h` and
`MulleCivetWebServer+OS.h`, and defines the library version API.

- **`#define MULLE_WEB_SERVER_VERSION ((0UL << 20) | (2 << 8) | 1)`**
  - Encoded major.minor.patch version (currently 0.2.1).

- **Version accessors** (all declared `static inline`, plus one `extern`):
  ```
  static inline unsigned int   MulleWebServer_get_version_major( void);
  static inline unsigned int   MulleWebServer_get_version_minor( void);
  static inline unsigned int   MulleWebServer_get_version_patch( void);
  extern uint32_t              MulleWebServer_get_version( void);
  ```
  - `MulleWebServer_get_version` returns the raw `MULLE_WEB_SERVER_VERSION`
    integer; the inline helpers extract major/minor/patch fields from it.

### 3.2. `MulleWebHandler.h`

#### `@protocol MulleWebHandler`
The contract every sub-handler of a `MulleWebHandlerManager` must obey.

- `- (NSObject <MulleWebHandler> *) handlerForKey:(NSString *) key MULLE_OBJC_THREADSAFE_METHOD;`
  - Returns the handler responsible for `key` (mutually recursive with the
    manager's lookup). Returns `self` in the default `NSObject` category
    implementation.
- `- (MulleCivetWebResponse *) manager:(MulleWebHandlerManager *) manager webResponseForWebRequest:(MulleCivetWebRequest *) request server:(MulleCivetWebServer *) server MULLE_OBJC_THREADSAFE_METHOD;`
  - Produces the response for a dispatched request. Implement this to handle a
    request; return `nil` if the request was fully handled by other means (e.g.
    streaming), or a response for the status/error otherwise.

#### `@interface MulleWebHandlerManager : MulleObject <MulleCivetWebRequestHandler, MulleWebHandler>`
The concrete, ready-to-use dispatcher. It is itself a
`MulleCivetWebRequestHandler`, so it can be installed directly via
`[server setRequestHandler:manager]`.

- **Key Fields:**
  - `NSRecursiveLock *_lock;` — guards the handler map (serving multiple threads).
  - `struct mulle_map _handlers;` — maps `NSString *key -> NSObject <MulleWebHandler> *`, backed by the mulle-allocator / `_MulleObjCContainerCopyKeyRetainValueCallback`.
- **Lifecycle:** Instances are created with `+object` (autoreleased convenience
  constructor); no manual `init`/`dealloc` needed in normal use.
- **Property:**
  - `@property( setter=setKeyValueCodingEnabled:) BOOL isKeyValueCodingEnabled;`
    - When `NO` (default), only the *first* non-empty path component is used to
      look up the handler and dispatch. When `YES`, the full URL path is
      traversed component by component, calling `handlerForKey:` on each
      successive handler (KVC-style nested dispatch).
- **Core Operations:**
  - `- (void) setHandler:(NSObject <MulleWebHandler> *) handler forKey:(NSString *) key MULLE_OBJC_THREADSAFE_METHOD;`
    - Registers `handler` under `key`. Pass `nil` as `handler` to remove the
      mapping for `key`. (TODO in header: rename to `setWebHandler:forKey:`.)
  - `- (NSObject <MulleWebHandler> *) handlerForKey:(NSString *) key MULLE_OBJC_THREADSAFE_METHOD;`
    - Returns the retained/autoreleased handler registered for `key`, or `nil`.
- **Inherited entry point:** `-webServer:webResponseForWebRequest:` (from
  `MulleCivetWebRequestHandler`) walks `[request URL] pathComponents`, dispatches
  to the found handler's `manager:webResponseForWebRequest:server:`, and returns
  the resulting response. If no handler matches, `self` is the fallback handler
  (its `manager:...` implementation returns `nil`).

#### `@interface NSObject( MulleWebHandler) <MulleWebHandler>`
Category making *any* object usable as a handler.

- `handlerForKey:` returns `self`.
- `manager:webResponseForWebRequest:server:` serves the object as JSON: for
  `MulleHTTPGet`, if the object responds to `mullePrintJSONToStream:`, it
  creates a `MulleCivetWebTextResponse`, sets `Content-Type: application/json`,
  streams `[self mullePrintJSONToStream:stream]`, finalizes the stream and sends
  chunked data; any other HTTP method yields
  `[server webResponseForError:501 errorDescription:@"We don't do that here" forWebRequest:request]`.

### 3.3. `MulleCivetWebServer+OS.h`

#### `@interface MulleCivetWebServer( OS)`
Category that bridges `MulleCivetWebServer` to the OS logging system.

- `- (void) log:(NSString *) format, ... MULLE_OBJC_THREADSAFE_METHOD;`
  - Formatted, varargs logging delegate; implemented over
    `NSLogArguments( format, args)`. Intended to be used (e.g. assigned as the
    server's log sink) so `MulleCivetWeb`'s internal logging goes through
    mulle-objc `NSLog`.

### 3.4. `MulleObjCDeps+MulleWebServer.h`

#### `@interface MulleObjCDeps( MulleWebServer)`
For the mulle-objc loader tie-in. Public so libraries depending on this one can
properly declare the load.

- `+ (struct _mulle_objc_dependency *) dependencies;`
  - Returns the `objc-deps.inc` dependency array (generated at build time) used
    by the `MulleObjcLoader` machinery.

## 4. Performance Characteristics

- **Handler lookup:** O(1) average via a `struct mulle_map` hash map keyed on
  `NSString`; O(n) worst case.
- **Path dispatch:** O(k) where k = number of URL path components walked by the
  manager (`MulleWebHandlerManager`).
- **Handler registration (`setHandler:forKey:`):** O(1) average map insert/remove.
- **Serving:** For the default `NSObject` handler, JSON is produced lazily into a
  buffered output stream and sent with chunked transfer encoding — memory use is
  O(chunk), not O(payload), so large dictionaries/plists can be served with low
  latency.
- **Thread-safety:** Safe for concurrent use; all shared `_handlers` map access
  is serialized under an internal `NSRecursiveLock`. Methods marked
  `MULLE_OBJC_THREADSAFE_METHOD` may be called from any thread. The underlying
  `MulleCivetWebServer` provides its own threading model (`num_threads` option).
- **Overhead:** Amounts to one hash-map lookup plus a dispatch per request
  above the base `MulleCivetWeb` processing; no additional I/O.

## 5. AI Usage Recommendations & Patterns

### Best Practices
- Use the umbrella header: `#import <MulleWebServer/MulleWebServer.h>` (or
  `#import <MulleWebServer/MulleWebHandler.h>` directly).
- Create `MulleWebHandlerManager` with the `+object` convenience constructor and
  register it as the server's request handler via
  `[server setRequestHandler:manager]`.
- Create a `MulleCivetWebServer` with `initWithCStringOptions:` (from
  `MulleCivetWeb`) using `num_threads` and `listening_ports` C-string options,
  and autorelease it.
- Implement a custom handler by conforming to `MulleWebHandler` (implement
  `manager:webResponseForWebRequest:server:`), or just register a plist/JSON
  object (e.g. `NSDictionary`) directly under a key.
- Return `nil` from `manager:webResponseForWebRequest:server:` if you have
  already sent the response yourself (e.g. streamed it). Return `nil` from a
  `MulleCivetWebRequestHandler` when the request should not be answered by that
  handler.
- Use `[server webResponseForError:code errorDescription:... forWebRequest:request]`
  (from `MulleCivetWeb`) to produce error responses.
- Verify the `MulleWebServer_get_version_*` helpers against
  `MULLE_WEB_SERVER_VERSION` when version-gating behavior.

### Common Pitfalls
- **Do not** look for a `MulleWebServer` class with `addRoute:`, middleware or
  block-based handlers — none of that exists. Routing is object-based
  (`MulleWebHandlerManager` + `MulleWebHandler`).
- **Do not** access `_lock` or `_handlers` directly; they are implementation
  details. Use `setHandler:forKey:` / `handlerForKey:`.
- `handlerForKey:` returns a *retained/autoreleased* object — do not over-release
  it.
- `setHandler:nil forKey:key` **removes** the handler; it does not install a
  null handler.
- HTTP methods other than `GET` are not served by the default `NSObject`
  handler (it answers 501); implement your own `MulleWebHandler` if you need
  POST/PUT etc.
- `isKeyValueCodingEnabled` changes dispatch semantics (full-path traversal vs.
  first-component-only). Remember to use the setter form
  `setKeyValueCodingEnabled:` / read via `isKeyValueCodingEnabled` (no
  dot-syntax).
- Do not call `-release` on objects you did not own; use autoreleased
  `+object`/factory results (Mulle Obj-C conventions).

### Idiomatic Usage
- Install a JSON object as endpoint in a few lines:
  ```
  manager = [MulleWebHandlerManager object];
  [server setRequestHandler:manager];
  [manager setHandler:@{ @"foo": @"bar" }
               forKey:@"foo"];
  ```
- For richer control, conform to `MulleWebHandler` and check
  `[request method]` against `MulleHTTPGet` guards, streaming with
  `[response createStreamAndSendHeaderData]`, `mullePrintJSONToStream:`,
  `[stream flush]` and `[response sendChunkedContentData]`.

## 6. Integration Examples

Coding style: 3-space indent, Allman braces, aligned declarations, one
variable per line, C89 declaration-at-top rules, `return( expr);` and no
`alloc`/`init` outside `-init` (Obj-C examples use factory/`+object`).

### Example 1: Serving an NSDictionary as JSON under `/foo`

This uses the stock `MulleWebHandlerManager`: the `NSDictionary` is registered
under the key `"foo"`, and the `NSObject( MulleWebHandler)` category streams it
back as `application/json` for `GET /foo`.

```objc
#import <MulleWebServer/MulleWebServer.h>
#include <stdlib.h>
#include <unistd.h>


static char  *options[] =
{
   "num_threads", "1",
   "listening_ports", "8080", // change the port at will
   NULL, NULL
};


int   main( void)
{
   MulleCivetWebServer    *server;
   MulleWebHandlerManager *manager;

   server  = [[[MulleCivetWebServer alloc] initWithCStringOptions:options] autorelease];
   manager = [MulleWebHandlerManager object];

   // any object that responds to mulleJSONDescription / mullePrintJSONToStream:
   // will serve itself as JSON
   [manager setHandler:@{ @"foo": @"bar" }
                forKey:@"foo"];

   [server setRequestHandler:manager];

   mulle_fprintf( stderr, "%s\n", [[server openPortInfos] UTF8String]);

   // run until q is pressed
   while( getchar() != 'q')
      ;

   [server mullePerformFinalize];

   return( 0);
}
```

### Example 2: Custom handler with method-based dispatch

A `MulleWebHandler` conforming object that answers `GET` itself (streaming JSON
in chunked transfer encoding) and returns a 501 error for other methods.

```objc
#import <MulleWebServer/MulleWebServer.h>


@interface MyWebHandler : MulleObject <MulleWebHandler>
@end


@implementation MyWebHandler

- (MulleCivetWebResponse *)  manager:(MulleWebHandlerManager *) manager
            webResponseForWebRequest:(MulleCivetWebRequest *) request
                              server:(MulleCivetWebServer *) server
{
   MulleObjCBufferedOutputStream   *stream;
   MulleCivetWebTextResponse       *response;
   NSDictionary                    *plist;

   if( [request method] != MulleHTTPGet)
      return( [server webResponseForError:501
                         errorDescription:@"We don't do that here"
                            forWebRequest:request]);

   response = [MulleCivetWebTextResponse webResponseForWebRequest:request];
   [response setHeaderValue:@"application/json"
                      forKey:MulleHTTPContentTypeKey];

   stream = [response createStreamAndSendHeaderData];
   plist  = @{ @"hello": @"world" };
   [plist mullePrintJSONToStream:stream];
   [stream flush];
   [response sendChunkedContentData];   // we sent the data ourselves

   return( nil);
}

@end


static char  *options[] =
{
   "num_threads", "1",
   "listening_ports", "8081",
   NULL, NULL
};


int   main( void)
{
   MulleWebHandlerManager   *manager;
   MulleCivetWebServer      *server;
   MyWebHandler             *handler;

   server  = [[[MulleCivetWebServer alloc] initWithCStringOptions:options] autorelease];
   manager = [MulleWebHandlerManager object];
   handler = [MyWebHandler object];

   [manager setHandler:handler
                forKey:@"foo"];
   [server setRequestHandler:manager];

   while( getchar() != 'q')
      ;

   [server mullePerformFinalize];

   return( 0);
}
```

### Example 3: Full-path (KVC) dispatch

With `isKeyValueCodingEnabled`, the manager walks the *whole* URL path,
asking each handler for a sub-handler via `handlerForKey:`.

```objc
#import <MulleWebServer/MulleWebServer.h>


static char  *options[] =
{
   "num_threads", "1",
   "listening_ports", "8082",
   NULL, NULL
};


int   main( void)
{
   MulleWebHandlerManager   *manager;
   MulleCivetWebServer      *server;

   server  = [[[MulleCivetWebServer alloc] initWithCStringOptions:options] autorelease];
   manager = [MulleWebHandlerManager object];

   [manager setKeyValueCodingEnabled:YES];   // traverse the full path
   [manager setHandler:@{ @"nested": @"value" }
                forKey:@"a"];
   [server setRequestHandler:manager];

   [server mullePerformFinalize];

   return( 0);
}
```

## 7. Dependencies

Direct `mulle-sde` dependencies (from `.mulle/etc/sourcetree/config`):

- `MulleCivetWeb` — HTTP server, request/response classes, `MulleCivetWebServer` (the web serving engine)
- `mulle-objc-tools` — lists mulle-objc runtime information (no-header, no-import, no-link build dependency)

The generated version check `src/reflect/_MulleWebServer-versioncheck.h` pins the
minimum acceptable `MulleCivetWeb` version to `MULLE_CIVET_WEB_VERSION_MIN`
`((0UL << 20) | (17 << 8) | 20)` (0.17.20); builds against an older
`MulleCivetWeb` are rejected at compile time.

## 8. Shortcut

The previous `index.md` was committed in `e5f6dda` (2026-09-07); since then the
version was bumped to 0.2.1 and the unused `MulleFoundation` and
`MulleObjCJSMNFoundation` dependencies were dropped (the `mulle-objc-list` build
dependency was renamed to `mulle-objc-tools`). This revision also raises the
minimum `MulleCivetWeb` version required by the generated version check to
0.17.20. This document replaces an earlier version that documented nonexistent
API (a `MulleWebServer` class with
`addRoute:`/`addMiddleware:`/block handlers); the true public surface lives in
`MulleWebHandler.h`, `MulleCivetWebServer+OS.h`, and the version API in
`MulleWebServer.h`.