# Setting up a webhook to automatically create url rewrites for documents
For some prisimic documents it is desirable to create automatically url rewrites within Magento. For example if you replace default cms pages with Prismic pages, the url rewrites needs to be adjusted to the primsic page like this: 
![image](https://user-images.githubusercontent.com/2726055/176637823-c230f435-40bd-43bf-be3b-09f77986c9ab.png)

This process can be automated if you setup a webhook in Prismic and select the documents you want to automate in de system configuration. 
The webhook is: https://your-url.com/prismicio/webhook/url and you can configure the webhook like:

![image](https://user-images.githubusercontent.com/2726055/176640213-df7c3bc5-441c-49b6-a26c-eec7f0b45952.png)

In Magento you can find the settings under Store -> Configuration -> Elgentos -> PrismicIO -> Content type for automatic url rewrites
![image](https://user-images.githubusercontent.com/2726055/176640955-93a21e63-b905-45b6-b3cc-3419953cbe59.png)

# Setting up a webhook to automatically flush the full_page cache for documents