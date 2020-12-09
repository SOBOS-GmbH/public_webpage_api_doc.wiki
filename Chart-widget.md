You can freely integrate every of our station's waterlevels into your own website. Follow these 3 steps
1. Open our website at http://earlyfloodalert.com
1. Click on the gauge station that you want to integrate
1. Click on "Share" and "Embed HTML diagram"
1. Copy the iframe-code into your HTML page and you are good to go.

# Waterlevel in an iFrame
![Waterlevel of a gauge in a chart](https://github.com/SOBOS-GmbH/pegelalarm_public_paw_doc/blob/master/images/chart_waterlevel.png)

## Customize HTML code
You can customize the iframe's content using some HTML and CSS
```HTML
<iframe
	src="https://pegelalarm.at/paw/chart.html?commonid=205641-at&lang=de&autoReloadMins=3"
	width="100%" height="303px"
	style="border:0px"
	name="waterchart">
</iframe>
```



# Attributes
## Response attribute description
| Name          | Optional        | Example         | Description
| ------------- | --------------- | --------------- | -----------
| src           | no              | https://pegelalarm.at/paw/chart.html?commonid=205641-at&lang=de&autoReloadMins=3
| src.commonid  | no              | 205641-at       | The unique id of this measurement station.
| src.lang      | yes             | en              | The language in which the chart should be displayed. Possible values: de, en and it
| src.autoReloadMins | yes        | 5               | Defines if and how often - in minutes - the chart should be reloaded. 0 means no auo-reload.
| src.timeWindow| yes             | 7day            | Defines number of days to be displayed
| src.type      | yes             | height          | Defines if you want to initially show waterlevels in '_height_' (cm) or '_flow_' (m³/s)
| src.customerCss | yes           | https://...     | Defines a URL to your custom CSS file.
| width         | no              | 100%            | The width of the iFrame in % of the full page or as pixel value. A minimum for this value is 360px.
| height        | yes             | 303px           | The height of the iFrame in pixels. Suggested value is 303 px.
| style         | yes             | border:0px      | The height of the iFrame in pixels. Suggested value is 303 px.
| name          | yes             | Flood info      | A title on top of the iFrame.


# Optional CSS
If you want to adapt the look of the iFrame to match your containing website, you can customize the iFrame using CSS.

## Example CSS: Dark theme 
```CSS
body {
	background-color: #000000;
	overflow:hidden;
}

table#stationdetail {
	background-color: #000000;
	color: darkgrey;
}

div#datachart {
	background-color: #000000;
	color: white;
}

div#chartfooter {
	background-color: #000000;
}
/* header details */
table#stationdetail td#stationimage {background-color: #000000;}
table#stationdetail td#stationtitle {background-color: #000000;}

table#stationdetail td#stationvalue {background-color: #000000;}
table#stationdetail td#stationdate {background-color: #000000;}

/* buttons */
.btn-default {background-color: #000000;}
.btn-default.active, .btn-default:hover, .btn-default.active:hover {background-color: #85b1da;}

/* chart layout */

/*axis text*/
div#datachart svg text {
	fill: #ABC9E5;
}
/* water area */
div#datachart svg path[stroke="none"] {
	fill: #1D387F;
}

/* water line */
div#datachart svg path[stroke="#2164b0"] {
	stroke: #3B6FFF;
}
/* water value point */
div#datachart svg circle {
	fill: #648DFF;
	stroke: #648DFF;
}

/* chart hover area (bubble) */

/* bubble color */
div#datachart .morris-hover.morris-default-style {
	color: white;
	background-color: #000000;
	border-color: #6095CB;
	
}
/* bubble text color */
div#datachart .morris-hover-point{
	color: white !important;
}

#d4 {
	visibility: hidden !important;
}

div#d4 {
	visibility: hidden !important;
}

#d3 {
	visibility: hidden !important;
}

div#d3 {
	visibility: hidden !important;
}

#timecontroller {
	visibility: hidden !important;
}

#d1l2 {
	visibility: hidden !important;
}

div#d1l2 {
	visibility: hidden !important;
}

#d2 {
	color: white !important;
}
```


