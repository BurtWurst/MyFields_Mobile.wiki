#Overview

The Greenbug Sample Stop page is a series pages that allows the user to take multiple samples for greenbugs in their field. 

#Description

The Greenbug Sample Stop page is a series of a minimum of 5 stops, where each stop is comprised of 6 samples (3 aphid samples, 3 mummy samples), for a total of 30 samples. After each stop, the amount of aphids and mummy's is added to a global sum which is then used in the greenbug threshold algorithm to determine whether the user needs to spray their field for greenbugs based off of the count or if they should not spray based off of the number of mummy's. If the the count of aphids is within a margin where a recommendation cannot be presented, a new set of 5 stops will be presented to the user and the thresholds will be calculated again based off the number of stops as well as the total number of aphids or mummy's found. This can go up to 6 different stop cycles for a total of 180 samples between mummy and aphid counts, 90 each. 

![Greenbug Sample Stop Page](https://github.com/BurtWurst/MyFields_Mobile/wiki/images/GreenbugSampler.png)

#Future Work

This page might need to be revamped or recreated for each one of the sample method types. 
