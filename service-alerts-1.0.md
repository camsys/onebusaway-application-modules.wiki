```
<!-- Service Alerts 1.0 DTD

This is the specification for Service Alerts as output by OneBusAway via RSS

-->

<!ELEMENT rss (channel)>
<!ATTLIST rss version CDATA #FIXED "2.0">
<!ELEMENT channel ((item+)|
                   (title,link,description,(language|copyright|
                    managingEditor|webMaster|pubDate|lastBuildDate|
                    category|generator|docs|cloud|ttl|image|
                    textInput|skipHours|skipDays|oba:ServiceAlerts)*))>

<!ELEMENT title (#PCDATA)>
<!ELEMENT link (#PCDATA)>
<!ELEMENT description (#PCDATA)>
<!Element oba:ServiceAlerts (oba:ServiceAlert+) >
<!Element oba:ServiceAlert (id,summary,description,reason,severity,(PublicationWindows|AffectsClauses)*)>
<!ELEMENT id (#PCDATA)>
<!ELEMENT summary (#PCDATA)>
<!ELEMENT description (#PCDATA)>
<!-- 
reason can be the following values:
(UNKNOWN_CAUSE|OTHER_CAUSE|TECHNICAL_PROBLEM|STRIKE|DEMONSTRATION|ACCIDENT|HOLIDAY|WEATHER|MAINTENANCE|CONSTRUCTION|POLICE_ACTIVITY|MEDICAL_EMERGENCY) 
 -->
<!ELEMENT oba:reason (#PCDATA)>
<!-- 
severity can be the following values:
(noImpact|undefined|unknown|verySlight|slight|normal|severe|verySevere)
 -->
<!Element oba:severity (#PCDATA)>

<!Element oba:PublicationWindows (oba:TimeRange*) >
<!Element oba:TimeRange ((oba:from|oba:to)*) >
<!-- milliseconds since epoch -->
<!Element oba:from (#PCDATA) >
<!-- milliseconds since epoch -->
<!Element oba:to (#PCDATA) >

<!Element oba:AffectsClauses (oba:Affect*) >
<!Element oba:Affect (oba:Agency*) >
<!Element oba:Agency (oba:agencyId,(oba:routeId|oba:stopId|oba:tripId)*) >
<!ELEMENT oba:agencyId (#PCDATA)>
<!ELEMENT oba:routeId (#PCDATA)>
<!ELEMENT oba:stopId (#PCDATA)>
<!ELEMENT oba:tripId (#PCDATA)>

```