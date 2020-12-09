You can freely integrate every of our station's waterlevels into your own website. Follow these 4 simple steps
1. Open our website at http://earlyfloodalert.com
1. Click on the gauge station that you want to integrate
1. Click on "Share" and "Embed HTML diagram"
1. Copy the iframe-code into your HTML page and you are good to go.

# Example result
![Waterlevel of a gauge in a chart](https://github.com/SOBOS-GmbH/pegelalarm_public_paw_doc/blob/master/images/chart_waterlevel.png)

# Customize the Chart
You can customize the iframe's content using some HTML and CSS
```HTML
<iframe
	src="https://pegelalarm.at/paw/chart.html?commonid=205641-at&lang=de&autoReloadMins=3"
	width="100%" height="303px"
	style="border:0px"
	name="waterchart">
</iframe>
```

## Attributes
### Response attribute description
| Name          | Optional        | Example         | Description
| ------------- | --------------- | --------------- | -----------
| src           | no              | https://pegelalarm.at/paw/chart.html?commonid=205641-at&lang=de&autoReloadMins=3
| src.commonid  | no              | 205641-at       | The unique id of this measurement station.
| src.lang      | yes             | en              | The language in which the chart should be displayed. Possible values: de, en and it
| src.autoReloadMins | yes        | 3               | Define how often - in minutes - the chart should be reloaded. 0 means no auto-reload. Default is 4.
| src.timeWindow | yes            | 7day            | Define the number of days to be displayed.
| src.type      | yes             | height          | Define if you want to initially show waterlevels in '_height_' (cm) or '_flow_' (m³/s)
| src.customerCss | yes           | https://...     | Define a URL to your custom CSS file.
| width         | no              | 100%            | The width of the iFrame in % of the full page or as pixel value. A minimum for this value is 360px.
| height        | yes             | 303px           | The height of the iFrame in pixels. Suggested value is 303 px.
| style         | yes             | border:0px      | The height of the iFrame in pixels. Suggested value is 303 px.
| name          | yes             | Flood info      | A title on top of the iFrame.

## Optional CSS
If you want to adapt the look of the iFrame to match your containing website, you can customize the iFrame using CSS. See above's parameter **_customerCss_**. We have prepared a few example CSS files to fasten your implementation. 
- Download one of the example CSS files from our server: [dark-chart.css](https://github.com/SOBOS-GmbH/pegelalarm_public_paw_doc/blob/master/css-examples/dark-chart.css), [grey-chart.css](https://github.com/SOBOS-GmbH/pegelalarm_public_paw_doc/blob/master/css-examples/grey-chart.css), [bright-chart.css](https://github.com/SOBOS-GmbH/pegelalarm_public_paw_doc/blob/master/css-examples/bright-chart.css), [customer-chart.css](https://github.com/SOBOS-GmbH/pegelalarm_public_paw_doc/blob/master/css-examples/customer-chart.css)
- Adapt the CSS file to your UI needs
- Upload the CSS file to your server
- Refer to the CSS-file in the URL-parameter 'customerCss' of the 'src'-URL


