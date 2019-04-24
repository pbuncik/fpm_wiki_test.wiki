## Description
 The cube **}APQ Time Relative Time Lookup** is largelly maintained automatically via rules using TM1 time functions.  Manual data entry by  a system administrator may be required to select alias display values for time dimensions or to effect an override of the system generated  "current" or "last" time period if this needs to remain static for a given period for reporting purposes (e.g. month or quarter end). For  custom added time dimensions depending on the dimension structure and naming of the elements it may be necessary to write some custom rules  in this cube in order for the automated time maintenance process to work for a newly configured time dimension.  
 The automated time dimension maintenance process is carried out by the process **}APQ.Dim.Time.RelativeTimeConsAndSubs.Update** which reads  this cube as a data source and cross checks all dimensions defined in **}APQ Time Dimensions** whether they contain any of the relative time  elements defined in **}APQ Relative Time Periods** (such as "Current Month", "Last Month", etc.).  For all cases where the relative time reporting  element(s) exist the TI process can automatically maintain both a consolidation and a subset for the relative time period. The consolidations are  maintained by default, subset creation must be switched on on a _per relative time period, per alternate hierarchy_ basis. The switch for subset creation  is in this cube. The process should be scheduled to run on a daily basis in order to maintain all relative time reporting consolidations and subsets.  
      
**Note:**     
 As lookup cube only with strings and no consolidation there is no need for SkipCheck or Feeders.  
## Full Cube Dependencies
[}APQ Time Relative Time Lookup](}APQ-Time-Relative-Time-Lookup)  
[}ElementAttributes_}APQ Time Date Lookup](}ElementAttributes_}APQ-Time-Date-Lookup)  
[}ElementAttributes_}APQ Time Dimensions](}ElementAttributes_}APQ-Time-Dimensions)  
[}ElementAttributes_}APQ Time Month](}ElementAttributes_}APQ-Time-Month)  
[}ElementAttributes_}APQ Time Quarter](}ElementAttributes_}APQ-Time-Quarter)  
[}ElementAttributes_}APQ Time Relative Time Periods](}ElementAttributes_}APQ-Time-Relative-Time-Periods)  
[}ElementAttributes_}APQ Time Year](}ElementAttributes_}APQ-Time-Year)  
[}ElementAttributes_}APQ Time Year-Month](}ElementAttributes_}APQ-Time-Year-Month)  
[}ElementAttributes_}APQ Time Year-Week Lookup](}ElementAttributes_}APQ-Time-Year-Week-Lookup)  
