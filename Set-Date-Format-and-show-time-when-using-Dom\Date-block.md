You can set the date format and whether or not to show the time in the Dom\Date block by setting arguments through `setData`:

```xml
<block class="Elgentos\PrismicIO\Block\Dom\Date" template="data.datetime">
    <arguments>
        <argument name="showTime" xsi:type="boolean">true</argument>
        <argument name="format" xsi:type="number">3</argument>
    </arguments>
</block>
```

The value for the format is a constant from [\IntlDateFormatter](https://www.php.net/manual/en/class.intldateformatter.php). The value for `showTime` will be cast to an int, so the string `false` will actually be cast to bool `true`.