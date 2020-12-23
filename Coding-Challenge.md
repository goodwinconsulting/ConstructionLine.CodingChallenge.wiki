Hi Guys,

### Bugs
I fixed some bugs in the `SearchEngineTestsBase` class. The `AssertSizeCounts` and `AssertColorCounts` had invalid search criteria when determining the expected count. 

### Search
I have implemented the `Search` method in the `SearchEngine` class. It uses a `HashSet` to store the data. This will result in faster search than a standard list. 

There is a LINQ statement which searches for the shirts based on the search conditions. 

There are two methods; `DetermineColorCount` and `DetermineSizeCount` which figure out the count by iterating through the available colors. If additional colors or sizes are added this will still work fine. 

### Unit Tests
In the `SearchEnginePerformanceTests` class, I have added a new unit test `Fifty_Thousand_Records_Should_Be_Under_100_Milliseconds` which proves the search takes less than 100 milliseconds.  

I have also added some additional unit tests in `SearchEngineTests` to improve the code coverage. 

### Code Coverage
The code coverage is 100%. 
