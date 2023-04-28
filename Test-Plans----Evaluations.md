## Test 1: Run extension on Chrome browser with various amounts of history data

Cases:
> - Frequent Chrome use
> - Minimal Chrome use
> - No Chrome use

### Results
We have noticed that the speed of the graph rendering and search functionalities are dependent on the amount of data

### Fix
After noticing that some sites were being counted twice, improvements were made to the search algorithm by removing history items that had the generate tag

## Test 2: Run extension with history from various time frames
Cases:
> - No data for the past day
> - No data at all 

### Results: 
Application would crash

### Fix:
Implemented a fix that would deal with such case

## Test 3: Run extension on multiple operating systems
Cases:
> - MacOS
> - ChromeOs
> - Windows
> - Linux 

### Results:
Functional on all systems and no issues with API calls

## Test 4: Run extension on various browsers
Cases:
> - Chrome 
> - Edge
> - Opera
> - Safari
> - FireFox

### Results:
Successful:
- Chrome 
- Edge
- Opera 

Not compatible:
- Safari
- FireFox 