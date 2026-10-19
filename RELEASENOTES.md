### 0.2.1







* document that MulleFoundation and MulleObjCJSMNFoundation are no longer dependencies
* note the mulle-objc-list build dependency renamed to mulle-objc-tools
* update documented version to 0.2.1




* document that MulleFoundation and MulleObjCJSMNFoundation are no longer dependencies
* note the mulle-objc-list build dependency renamed to mulle-objc-tools
* update documented version to 0.2.1




* MulleWebServer no longer imports or links MulleFoundation or MulleObjCJSMNFoundation
* removed the runtime version checks for both libraries
* consumers no longer need either library installed to build against MulleWebServer

## 0.2.0


feature: support CMake `add_subdirectory` consumers via target-based dependency linking

* dependency libraries are now resolved as CMake targets and exported transitively, so a single ``target_link_libraries(app` PRIVATE MulleWebServer)` links all required dependencies when embedding via `add_subdirectory`
* all-load (whole-archive) dependencies are propagated with `LINK_LIBRARY:WHOLE_ARCHIVE` to preserve force-load/startup semantics
* all-load link lists are deduplicated and private link targets are scoped with PRIVATE
* MulleFoundation is now registered in the runtime category-dependency table
* source files now carry the standard mulle-kybernetiK license header
