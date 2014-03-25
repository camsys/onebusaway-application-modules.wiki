{{{
    # 512 is duplicated between ST and CT; ST data is more complete
    {"op":"remove","match":{"file":"routes.txt","route_short_name":"512"}}
    {"op":"remove","match":{"file":"trips.txt","route.route_short_name":"512"}}
}}}