HDFS NNThroughputBenchmark is a benchmark tool for measuring the performance of a name-node. It runs a series of client threads on a single node and performs various operations against the name-node. If no name-node is configured, the benchmark will start a name-node in the same process (standalone mode) and perform the operations by directly calling the name-node methods. Otherwise, the benchmark will perform the operations against a remote name-node using client protocol Remote Procedure Calls (RPCs) (remote mode). In either case, all clients are running locally on a single node rather than remotely across different nodes. This is done to eliminate the overhead of RPC connections and serialization and reveal the maximum performance of the name-node. We modified the workload generation in the benchmark codebase to run in large-scale environments for our analysis.

For more information, see the [link](https://hadoop.apache.org/docs/r3.2.0/hadoop-project-dist/hadoop-common/Benchmarking.html) provided. Please adjust the command line parameters as needed.

### Create

```
$ ./bin/hadoop org.apache.hadoop.hdfs.server.namenode.NNThroughputBenchmark -fs hdfs://localhost:9000 -op create -threads 1 -files 2 -filesPerDir 1000 -keepResults -logLevel INFO
```

### Open

```
$ ./bin/hadoop org.apache.hadoop.hdfs.server.namenode.NNThroughputBenchmark -fs hdfs://localhost:9000 -op Open -threads 1 -files 2 -filesPerDir 1000 -keepResults -logLevel INFO
```

### Delete

```
$ ./bin/hadoop org.apache.hadoop.hdfs.server.namenode.NNThroughputBenchmark -fs hdfs://localhost:9000 -op delete -threads 1 -files 2 -filesPerDir 1000 -keepResults -logLevel INFO
```

### Mkdir

```
$ ./bin/hadoop org.apache.hadoop.hdfs.server.namenode.NNThroughputBenchmark -fs hdfs://localhost:9000 -op mkdirs -threads 1 -dirs 2 -dirsPerDir 1000 -keepResults -logLevel INFO
```

### Rename

```
$ ./bin/hadoop org.apache.hadoop.hdfs.server.namenode.NNThroughputBenchmark -fs hdfs://localhost:9000 -op rename -threads 1 -files 2 -filesPerDir 1000 -keepResults -logLevel INFO
```

### Clean

```
$ ./bin/hadoop org.apache.hadoop.hdfs.server.namenode.NNThroughputBenchmark -fs hdfs://localhost:9000 -op clean -keepResults -logLevel INFO
```

### Recursive Delete a Directory

```
$ ./bin/hadoop org.apache.hadoop.hdfs.server.namenode.NNThroughputBenchmark -fs hdfs://localhost:9000 -op create -threads 1 -files 2 -filesPerDir 1000 -keepResults -logLevel INFO
$ ./bin/hadoop org.apache.hadoop.hdfs.server.namenode.NNThroughputBenchmark -fs hdfs://localhost:9000 -op renameDir -keepResults -logLevel INFO
```