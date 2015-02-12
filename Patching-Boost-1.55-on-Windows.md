The runtime library of Visual Studio 2013 and earlier [has a bug](https://connect.microsoft.com/VisualStudio/feedback/details/750951/std-locale-implementation-in-crt-assumes-all-facets-to-be-allocated-on-crt-heap-and-crashes-in-destructor-in-debug-mode-if-a-facet-was-allocated-by-a-custom-allocator) that will cause appleseed to crash when exiting. One of the solution to this problem is to patch Boost according to the instructions below.

The inspiration for this patch comes directly from [this Boost ticket](https://svn.boost.org/trac/boost/ticket/7211).

You will need to edit two files:

##### `libs\filesystem\src\windows_file_codecvt.hpp`

```diff
--- windows_file_codecvt.hpp.original	Fri Jan  2 13:03:40 2015
+++ windows_file_codecvt.hpp	Tue Dec 30 19:14:19 2014
@@ -26,8 +26,8 @@
     : public std::codecvt< wchar_t, char, std::mbstate_t >  
   {
   public:
-    explicit windows_file_codecvt()
-        : std::codecvt<wchar_t, char, std::mbstate_t>() {}
+    explicit windows_file_codecvt(size_t refs = 0)
+        : std::codecvt<wchar_t, char, std::mbstate_t>(refs) {}
   protected:
 
     virtual bool do_always_noconv() const throw() { return false; }
```

##### `libs\filesystem\src\path.cpp`

```diff
--- path.cpp.original	Fri Jan  2 13:12:39 2015
+++ path.cpp	Wed Dec 31 09:21:10 2014
@@ -801,7 +801,7 @@
   inline std::locale default_locale()
   {
     std::locale global_loc = std::locale();
-    std::locale loc(global_loc, new windows_file_codecvt);
+    std::locale loc(global_loc, new windows_file_codecvt(1));
     return loc;
   }
 
@@ -822,7 +822,7 @@
 
 #elif defined(BOOST_WINDOWS_API) && !defined(BOOST_FILESYSTEM_STATIC_LINK)
 
-  std::locale path_locale(std::locale(), new windows_file_codecvt); 
+  std::locale path_locale(std::locale(), new windows_file_codecvt(1)); 
 
   const std::codecvt<wchar_t, char, std::mbstate_t>*
     codecvt_facet_ptr(&std::use_facet<std::codecvt<wchar_t, char, std::mbstate_t> >
```