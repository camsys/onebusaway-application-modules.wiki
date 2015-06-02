#summary King County Metro GTFS Calendar Modifications

{{{
# All known exception codes
# AO, BD, BI, BS, LD, LE, LK, MD, RW, SD, UW

# Change Dates
# 114 - 2010-02-06 to 2010-06-11
# 115 - 2010-06-12 to 2010-10-01
# 116 - 2010-10-02 to 2011-02-04
# 117 - 2011-02-05 to 2011-06-11

# See also http://metro.kingcounty.gov/up/holiday-service.html

# Holidays - No Service, Except Sunday Service
date=2011.05.30 => remove
changeDate=117 scheduleType=SUNDAY => add date=2011.05.30

# Partial Holiday Scheduling
exceptionCode=BS,SD,RW date=2011.02.21 => remove

# University of Washington
exceptionCode=UW date=2011.02.21,2011.03.21-2011.03.25 => remove

# School Scheduling

# BD - Bellevue School District
exceptionCode=BD date=2010.02.15,2010.03.22-2010.03.26,2010.06.14-2010.06.18,2010.11.11,2010.11.26,2010.12.20-2010.12.31,2011.01.17 => remove

# LD - Lake Washington High - http://lakewashington.intand.com/index.php?type=view&action=year&year=2009
exceptionCode=LD date=2010.02.15,2010.03.22-2010.03.26,2010.06.14-2010.06.18,2010.11.11,2010.11.26,2010.12.20-2010.12.31,2011.01.17 => remove

# LE - Evergreen School in Shoreline - Not really sure about this one
exceptionCode=LE date=2010.02.15,2010.03.22-2010.03.26,2010.06.14-2010.06.18,2010.11.11,2010.11.26,2010.12.20-2010.12.31,2011.01.17 => remove

# LK - Lakeside Middle School - http://www.lakesideschool.org/podium/default.aspx?t=122427
exceptionCode=LK date=2010.02.15,2010.03.22-2010.03.26,2010.06.14-2010.06.18,2010.11.11,2010.11.26,2010.12.20-2010.12.31,2011.01.17 => remove

# MD - Mercer Island High School
exceptionCode=MD date=2010.02.15,2010.03.22-2010.03.26,2010.06.14-2010.06.18,2010.11.11,2010.11.26,2010.12.20-2010.12.31,2011.01.17 => remove

# The following have no special handling that I know of
# BI - Boeing Everett Route
}}}