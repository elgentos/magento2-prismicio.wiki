You can set the date format and whether or not to show the time in the Dom\Date block by setting arguments through `setData`:

```xml
<block class="Elgentos\PrismicIO\Block\Dom\Date" template="data.datetime">
    <action method="setData">
        <argument name="name" xsi:type="string">format</argument>
        <argument name="value" xsi:type="string">3</argument>
    </action>
    <action method="setData">
        <argument name="name" xsi:type="string">showTime</argument>
        <argument name="value" xsi:type="string">1</argument>
    </action>
</block>
```

The value for the format is a constant from [\IntlDateFormatter](https://www.php.net/manual/en/class.intldateformatter.php). The value for `showTime` will be cast to an int, so the string `false` will actually be cast to bool `true`.