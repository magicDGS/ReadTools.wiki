# Common failures

* __Exception in thread "main" java.lang.NoClassDefFoundError: org/xerial/snappy/LoadSnappy__

  If your command fail with this error, the solution is to re-run it using `java -Dsnappy.disable=true -jar ReadTools.jar`.
  This is a known bug of one of the libraries used in ReadTools that may be solved in the future.