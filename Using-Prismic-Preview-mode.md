# Using Prismic Preview Mode

Configure the Settings > Previews section in Prismic and set the preview route to `/prismicio/preview`, like this:

![image](https://user-images.githubusercontent.com/431360/216628957-e621cc73-cb02-4c4b-b52f-99e5219dbd99.png)

You can add multiple preview routes, so you can add your local & staging environments as well and choose one environment when starting Preview Mode:

![image](https://user-images.githubusercontent.com/431360/216629143-9699c108-6a4e-492d-b8da-34e8f163fc2d.png)

## Using Preview with Varnish on production

Add the following to your `.vcl` file in `sub vcl_recv {}` to use [Prismic Preview](https://user-guides.prismic.io/en/articles/781294-how-to-set-up-a-preview) with Varnish;

```
    if (req.http.Cookie ~ "io.prismic.preview") {
        return (pass);
    }
```

This will bypass Varnish caching when the preview cookie has been set. Note; this causes Magento to skip Varnish for the remainder of the browsing session for ALL pages (not just the preview pages).