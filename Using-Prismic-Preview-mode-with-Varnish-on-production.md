# Varnish 4.x

Add the following to your `.vcl` file in `sub vcl_recv {}` to use [Prismic Preview](https://user-guides.prismic.io/en/articles/781294-how-to-set-up-a-preview) with Varnish;

```
    if (req.http.Cookie ~ "io.prismic.previewSession") {
        return (pass);
    }
```

This will bypass Varnish caching when the preview cookie has been set. Note; this causes Magento to skip Varnish for the remainder of the browsing session for ALL pages (not just the preview pages).