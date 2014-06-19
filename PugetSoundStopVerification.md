# Puget Sound Stop Verification
# place stops you expect to exist and optionally to be consolidated in this file
# results will be output in stop_verification.csv in bundle
# FORMAT:
# root_stop_id consolidated_stop_id_1 ....consolidated_stop_id_N
# where:
# root_stop_id is the stop that MUST exist
# and consolidated stops are stops that MUST NOT exist as they have been merged
# into the root stop
# e.g.
#{{{
# 1_280 29_1079 3_4241
#}}}
#
# NOTE: this file conveniently mimics the format of the stop consolidation file
{{{
1_280 29_1079 3_4241 3_15742
1_360 3_223 29_2631
1_320 3_1772 29_2909
1_99253      3_671
1_99252      3_670
1_60900      3_2282
3_20163      19_931   
1_91700      29_2644
1_76299      29_2325
1_76234      29_2233
}}}