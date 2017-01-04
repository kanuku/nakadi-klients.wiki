

# Testing
Executing `sbt test` will also execute the integration-tests in the it module as well!


#### Test against localhost
```sh
sbt clean test
```

#### Test against staging env
```sh
#######################################
# First: Run the tests
#######################################
sbt -DOAUTH2_ACCESS_TOKENS=yourToken \
   -DNAKADI_PORT=443 \
   -DNAKADI_SECURED_CONNECTION=true \
   -DNAKADI_VERIFY_SSL_CERTIFICATE=false \
   -DNAKADI_HOST=staging.test.zalan.do \
clean test

#######################################
# Second: Cleanup event-types
#######################################
sbt -DOAUTH2_ACCESS_TOKENS=yourToken \
    -DNAKADI_PORT=443 \
    -DNAKADI_SECURED_CONNECTION=true \
    -DNAKADI_VERIFY_SSL_CERTIFICATE=false \
    -DNAKADI_HOST=staging.test.zalan.do \
it/compile:"run-main CleanupCreatedTestEventTypes"
```



#### Generate coverage report
```sh
sbt -DOAUTH2_ACCESS_TOKENS=yourToken \
   -DNAKADI_PORT=443 \
   -DNAKADI_SECURED_CONNECTION=true \
   -DNAKADI_VERIFY_SSL_CERTIFICATE=false \
   -DNAKADI_HOST=staging.test.zalan.do \
clean coverage test coverageReport
```

