### Initialization

You must initialize your IAP checker with:

1. The IAB file of exclusion IP address CIDR ranges, and:
2. The IAB files of the exclusion and inclusion useragents

Here's a maximalist approach:

```java
// A File object pointing to your ip_exclude_current_cidr.txt file
File ipFile = new File("/path/to/ip_exclude_current_cidr.txt");

// File objects pointing to your include and exclude lists
File excludeUaFile = new File("/path/to/exclude_current.txt");
File includeUaFile = new File("/path/to/include_current.txt");

// This creates the IabClient object, which should be reused across
// lookups.
IabClient client = new IabClient(ipFile, excludeUaFile, includeUaFile);
```

For example files see the 
[test/resources](https://github.com/snowplow/iab-spiders-and-robots-java-client/tree/master/src/test/resources) 
sub-folder of the library repo.

### Performing a check

Let's assume that we have the following inputs:

```java
String useragent = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.10; rv:50.0) Gecko/20100101 Firefox/50.0";
InetAddress ipAddress = InetAddress.getByName("128.101.101.101");
Date accurateAt = new GregorianCalendar(2017, 2, 28).getTime();
```

where `accurateAt` is the datetime as of when the `useragent` and `ipAddress` are accurate.

There are two ways of doing a check:

```java
IabResponse iabResponse = client.check(useragent, ipAddress);
IabResponse iabResponse = client.checkAt(useragent, ipAddress, accurateAt);
```

It is allowed for either `useragent` or `ipAddress` to be null, but not both (throws an `IllegalArgumentException`).

In `check()`, the `accurateAt` is taken to be `now()` for the purposes of checking active versus inactive spider and bot useragents.

In `checkAt()`, the `accurateAt` must not be null.

### The IabResponse

The `IabResponse` is a POJO with the following fields:

```
iabResponse.spiderOrRobot = true | false
iabResponse.category = SPIDER_OR_ROBOT | ACTIVE_SPIDER_OR_ROBOT | INACTIVE_SPIDER_OR_ROBOT | BROWSER
iabResponse.reason = FAILED_IP_EXCLUDE | FAILED_UA_INCLUDE | FAILED_UA_EXCLUDE | PASSED_ALL
iabResponse.primaryImpact = PAGE_IMPRESSIONS | AD_IMPRESSIONS | PAGE_AND_AD_IMPRESSIONS | UNKNOWN | NONE
```