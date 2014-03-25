{{{
    # 512 is duplicated between ST and CT; ST data is more complete
    {"op":"remove","match":{"class":"Route","shortNname":"512"}},
    {"op":"remove","match":{"class":"Trip","route.route.id":"512"}}
}}}