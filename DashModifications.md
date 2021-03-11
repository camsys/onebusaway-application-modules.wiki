### machine readable
{{{
{"op":"update","match":{"class":"Route","id.id":"AT1+"},"update":{"shortName":"AT1 Plus"}}
{"op":"update","match":{"class":"Route","id.id":"AT1+"},"update":{"id":"AT1"}}
#{"op":"remove","match":{"class":"Route","id.id":"AT2X"}}
#{"op":"transform", "class":"org.onebusaway.gtfs_transformer.updates.RemoveStopsFromShapesStrategy"}
}}}