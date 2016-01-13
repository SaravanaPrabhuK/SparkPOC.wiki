Soome configurations to be used in the future.

/bin/spark-submit --class org.apache.spark.examples.SparkPi \
    --master <our url> \
    --num-executors 3 \
    --driver-memory 4g \
    --executor-memory 2g \
    --executor-cores 1 \
    lib/spark-examples*.jar \
    10
