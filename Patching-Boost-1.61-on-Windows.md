### Working around a crash on exit in Debug mode

The runtime library of Visual Studio 2013 and earlier [has a bug](https://connect.microsoft.com/VisualStudio/feedback/details/750951/std-locale-implementation-in-crt-assumes-all-facets-to-be-allocated-on-crt-heap-and-crashes-in-destructor-in-debug-mode-if-a-facet-was-allocated-by-a-custom-allocator) that will cause appleseed to crash when exiting. One of the solution to this problem is to patch Boost according to the instructions below.

The inspiration for this patch comes directly from [this Boost ticket](https://svn.boost.org/trac/boost/ticket/7211).

Apply the following patch with `patch -p0 < thispatch`:

```diff
--- libs/filesystem/src/path.cpp
+++ libs/filesystem/src/path.cpp
@@ -878,7 +878,7 @@
   {
 # if defined(BOOST_WINDOWS_API)
     std::locale global_loc = std::locale();
-    return std::locale(global_loc, new windows_file_codecvt);
+    return std::locale(global_loc, new windows_file_codecvt(1));
 # elif defined(macintosh) || defined(__APPLE__) || defined(__APPLE_CC__) \
   || defined(__FreeBSD__) || defined(__OpenBSD__) || defined(__HAIKU__)
     // "All BSD system functions expect their string parameters to be in UTF-8 encoding
```