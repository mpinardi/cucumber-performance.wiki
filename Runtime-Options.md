## Cucumber Perf
### Display Plugins
1. Null Display
   
   This is the default display plugin. No output will be made to console.
   
   > **Example:** null_display
2. Detail Display
   
   This plugin will write out a single line summary of execution.
   
   > **Example:** detail_display
### Summary Plugins
1. Null Summary
   > No output will be made to console.
   
   > **Example:** null_display
2. Default Summary
   > Prints out a complete report for each simulation executed. This is the default.
   
   > **Example:** default_summary
### Formatter Plugins
  These support postfix's for file names. 
  The | char separates the path from the postfix.

  A auto incremented number with padding is supported:
  > format: #[PADDING_ZEROS][START_NUM] example: #0001

  Time stamps are also supported:
  > format: @[JAVA_DATE_FORMAT] example: @HHmmss
1. SummaryText Formatter
   
   Creates a file with the text from the default summary.
   
   > **Example:** summary_text:file://C:/test/summary
2. Junit Formatter
   
   Creates a junit report for each scenario
   
   > **Example:** junit:target/junit-report.xml
3. Chartpoints Formatter
   
   Creates a csv file with points for creating charts.
 
   > **Example:** chart_points:file://C:/test/chartpoints
   
   This can also take a number as an option. Which is the number of points to calculate (with a default of 20).
  
   > **Example:** chart_points:file://C:/test/chartpoints:50
4. Summary Text Formatter
   
   Creates a file with the results summary.

   > **Example:** summary_text:file://C:/test/chartpoints
4. Logger Formatter
   
   Creates and logs to a file.

   > **Example:** logger:file://C:/test/log.json

   Can also process an existing log file. This was also run any other formatter's after processing the file.

   > **Example:** logger:file://C:/test/log.json:file://C:/test/oldlog.json
## Cucumber
There are a few options in cucumber that will cause issues with Cucumber Perf.
1. Progress Reporter
   >This plugin writes out a character for the completion of each scenario.
    Because of this behavior Display Plugins in Cucumber Perf are disabled on use.
    This plugin can be useful if you want to run tests from eclipse and verify progress.
   
   >To disable pass in cucumber plugin "cucumber.formatter.NullFormatter"
1. Summary Printer
   >This plugin write out a summary of results for each feature completion.
    Since Cucumber-perf is running many features this can become quite ugly.

   >To disable pass in cucumber plugin "null_summary"