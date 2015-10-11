Setting up your master view is mandatory for Ticketit to integrate into your design

## Configuring the master view
Ticketit views system is developed to integrate with the current project master view (Ticketit uses [Bootstrap framwork](http://getbootstrap.com)).
The master view file is the main view file that is using "yield" to call header, content, footer sections. It should be located at resources/views (ex. resources/views/app.blade.php), open it and make sure it yields for page, content, and footer.

@yield('page')  Page section for passing the current page title
```blade
<header> ...
<title>My website - @yield('page')</title>
</header>
```
@yield('content')  Content section for the content
```blade
<body> ...
@yield('content')
...
</body>
```

@yield('footer')  Footer section for passing the jquery scripts, so make sure it is called after you call the jquery
```blade
<body> ...
@yield('content')
...
<script src="/js/jquery.min.js"></script>
..
@yield('footer')
</body>
```