#wview Local Weather Station
After hour of research and many broken attempts finally I found some almost working code and adjusted it to read some XML from a local (in the same network as the hub) web page. The idea was to export XML from my [wview](http://www.wviewweather.com/) weather station and create a SmartThings device that could display the data.

First I added a wview.xtx file to /etc/wview/html to actually export the XML. Then add the xtx to the html-templates.conf

    ###############################################################################
    ### RSS Feed XML Template
    ###############################################################################

    ### Standard Weather RSS feed template - file generated is wxrss.xml and can
    ### be added to any html template to add an RSS feed to that page
    wxrss.xtx
    wview.xtx

wview.xtx is designed to produce yahoo! weather like XML so that it was easy to read with openHAB.

    <?xml version="1.0" encoding="UTF-8"?>
    <query xmlns:yahoo="http://www.yahooapis.com/v1/base.rng"
        yahoo:count="1" yahoo:created="<!--stationDateMetric-->" yahoo:lang="en-US">
        <results>
            <channel>
                <title>WView Weather - <!--stationCity-->, <!--stationState--></title>
                <link>http://weather.diascuri.org/wview.xml</link>
                <description>WView Weather for <!--stationCity-->, <!--stationState--></description>
                <language>en-us</language>
                <lastBuildDate><!--stationDate-->T<!--stationTime-->EST</lastBuildDate>
                <ttl>60</ttl>
                <yweather:location
                    xmlns:yweather="http://xml.weather.yahoo.com/ns/rss/1.0"
                    city="<!--stationCity-->" country="United States" region="<!--stationState-->"/>
                <yweather:units
                    xmlns:yweather="http://xml.weather.yahoo.com/ns/rss/1.0"
                    distance="mi" pressure="<!--barUnit-->" speed="<!--windUnit-->" temperature="<!--tempUnit-->"/>
                <yweather:wind
                    xmlns:yweather="http://xml.weather.yahoo.com/ns/rss/1.0"
                    chill="<!--windChill-->" direction="<!--windDirectionDegrees-->" speed="<!--windSpeed-->"/>
                <yweather:atmosphere
                    xmlns:yweather="http://xml.weather.yahoo.com/ns/rss/1.0"
                    humidity="<!--outsideHumidity-->" pressure="<!--stationPressure-->" rising="<!--baromtrend-->" visibility=""/>
                <yweather:astronomy
                    xmlns:yweather="http://xml.weather.yahoo.com/ns/rss/1.0"
                    sunrise="<!--sunriseTime-->" sunset="<!--sunsetTime-->"/>
                <item>
                    <title>Conditions for <!--stationCity-->, <!--stationState--> at <!--stationTimeNoSecs--> EST</title>
                    <geo:lat xmlns:geo="http://www.w3.org/2003/01/geo/wgs84_pos#"><!--stationLatitude--></geo:lat>
                    <geo:long xmlns:geo="http://www.w3.org/2003/01/geo/wgs84_pos#"><!--stationLongitude--></geo:long>
                    <link>http://192.168.8.228/wview/wview.xml</link>
                    <pubDate><!--stationDate-->T<!--stationTime-->EST</pubDate>
                    <yweather:condition
                    xmlns:yweather="http://xml.weather.yahoo.com/ns/rss/1.0"
                        code="33" date="<!--stationDate-->T<!--stationTime-->EST"
                        temp="<!--outsideTemp-->" text=""/>
                    <guid isPermaLink="false">US<!--stationState--><!--stationDate--><!--stationTime-->EST</guid>
                </item>
            </channel>
        </results>
    </query>

Then it is important to understand the distinction between what runs in on the SmartThings servers and what on the local hub. See [local processing] (https://support.smartthings.com/hc/en-us/articles/209979766-Local-processing). Then there is a horribly confusing _man_ page for [hubAction] (http://docs.smartthings.com/en/latest/cloud-and-lan-connected-device-types-developers-guide/building-lan-connected-device-types/building-the-device-type.html). And finally I found some working code for a [DSC Alarm panel] (https://github.com/entrocode/SmartDSC/blob/master/devicetypes/DSCAlarmThing.groovy) (sadly I only have a serial port connected to my DSC panel).

From that I could finally build my device handler.

I have to say that converting degrees into compass direction was a bit of a challenge for a longtime "C" programmer muddling about with Groovy - but I eventually overcame it.

I guess there is work to be done t improve the look of the actual display - but I never have been all that into UI code.

[[https://github.com/dalanbrown/SmartThingsPublic/blob/master/images/local-weather-station.png|alt=local-weather-station]]
