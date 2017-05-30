#summary Everett Transit GTFS Modifications

{{{

# Add fare attributes
#{"op":"add","obj":{"file":"fare_attributes.txt", "fare_id":"1", "price":"1.0", "youth_price":"0.75", "senior_price":"0.25", "currency_type":"USD", "payment_method":"0", "transfers":"" }}
#{"op":"add","obj":{"file":"fare_attributes.txt", "fare_id":"2", "price":"2.25", "youth_price":"1.5", "senior_price":"1.0", "currency_type":"USD", "payment_method":"0", "transfers":"" }}

# Add fare rules
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"1" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"10" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"2", "route":"11" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"12" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"2" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"3" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"4" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"5" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"6" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"7" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"8" }}"
#{"op":"add","obj":{"file":"fare_rules.txt", "fare_id":"1", "route":"9" }}"

# Feed info
{"op":"update", "match":{"file":"feed_info.txt"}, "update":{"feed_id":"97"}}


}}}
