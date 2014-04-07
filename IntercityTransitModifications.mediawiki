#summary Intercity Transit (Olympia, WA) GTFS Modifications

# Note that this file is designed to be machine readable, so the full wiki syntax should not be used.

{{{

# Adjust stop locations
#{"op":"update","match":{"class":"Stop","id.id":"316"},"update":{"lat":47.033928,"lon":-122.897534}}
#{"op":"update","match":{"class":"Stop","id.id":"317"},"update":{"lat":47.033879,"lon":-122.899349}}

# Fix the stop names - remove direction from name (ex. "[wb]")
{"op":"update","match":{"class":"Stop"},"strings":{"name":{"\\s+\\[\\wb\\]\\s*$":""}}}

# Fix a bad shape
#{"op":"transform","class":"org.onebusaway.gtfs_transformer.updates.ShapeTransformStrategy","shape_id":"44","shape":"g|e~Gn`xlV?sA[aBC{BQoETlED|BV`B?rA","match_start":false,"match_end":false}
#{"op":"transform","class":"org.onebusaway.gtfs_transformer.updates.ShapeTransformStrategy","shape_id":"46","shape":"g|e~Gn`xlV?sA[aBC{BQoETlED|BV`B?rA","match_start":false,"match_end":false}

}}}