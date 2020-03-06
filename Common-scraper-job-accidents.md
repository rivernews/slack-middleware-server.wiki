## 1. Pubsub channel timed out

Potential cause:
### a. Shaky TravisCI port-forwarding
In the log you'll see after `kubectl port-forward` it succeed but later on perhaps before running `mvn exec` it prints some error saying connection refuse or whatsoever. Then the java lettuce library complains connection refuse.

### b. Longer TravisCI setup time
TravisCI took longer than usual to setup the environment, therefore scraper launched and subscribed to pubsub too late. Slack supervisor service previously had a timeout of 4 minutes. But [based on this travis job](https://travis-ci.com/rivernews/review-scraper-java-development-environment/builds/152118738) example, we see its run time hits 4 min 53 sec. It's likely that by the time of java scraper launched it was already passing 4 minute.

If you observe a longer, record-breaking travis setup time, you may either raise slack supervisor timeout, or ignore and just try again. You can set supervisor's environment variable `TRAVIS_SCRAPER_JOB_REPORT_INTERVAL_TIMEOUT_MS` instead of re-deploying, which can take 4-6 minutes.