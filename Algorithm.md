## Algorithm

#### 1. IP checks

First we check the IP address.

If the IP is listed or belongs to one of the CIDR ranges, then:

```java
iabResponse.spiderOrRobot = true
iabResponse.category = SPIDER_OR_ROBOT
iabResponse.reason = FAILED_IP_EXCLUDE
iabResponse.primaryImpact = UNKNOWN
```

Else continue...

#### 2. Include UA checks

Run a check for the useragent in the include file, making sure to take into account whether the pattern must match at the beginning of the useragent or not. 

If the useragent is **not** found in the include useragents file, then:

```java
iabResponse.spiderOrRobot = true
iabResponse.category = SPIDER_OR_ROBOT
iabResponse.reason = FAILED_UA_INCLUDE
iabResponse.primaryImpact = UNKNOWN
```

If we have found UA in the record with `active flag =  0 (false)`, we should check the `inactive date`:

  1. if `inactive date` is not present, then we entirely ignore current record and go to the next one
  2. if `inactive date` is present and `inactive date <= accurateAt` then  ignore current record and go to the next one
  3. if `inactive date` is present and `accurateAt < inactive date` then return above result (with `iabResponse.spiderOrRobot = true`)


Else continue...

#### 3. Exclude UA checks

Run a check for the useragent in the exclude file, making sure to take into account any exceptions to the pattern and whether the pattern must match at the beginning of the useragent or not.

If the useragent is found in the exclude file, then check if the `accurateAt` date is before or after the Inactive Date.

If our `accurateAt` date is before the Inactive Date (or that date is not set), then:

```java
iabResponse.spiderOrRobot = true
iabResponse.category = ACTIVE_SPIDER_OR_ROBOT
iabResponse.reason = FAILED_UA_EXCLUDE
```

Use column 5) the primary impact flag to determine:

```java
uaResponse.primaryImpact = PAGE_IMPRESSIONS | AD_IMPRESSIONS | PAGE_AND_AD_IMPRESSIONS
```

If our `accurateAt` date is after or equal the Inactive Date, then:

```java
iabResponse.spiderOrRobot = true
iabResponse.category = INACTIVE_SPIDER_OR_ROBOT
iabResponse.reason = FAILED_UA_EXCLUDE
```

Again, use column 5) the primary impact flag to determine:

```java
iabResponse.primaryImpact = PAGE_IMPRESSIONS | AD_IMPRESSIONS | PAGE_AND_AD_IMPRESSIONS
```

#### 4. Identifying a browser

Otherwise we have a browser:

```java
iabResponse.spiderOrRobot = false
iabResponse.category = BROWSER
iabResponse.reason = PASSED_ALL
iabResponse.primaryImpact = NONE
```