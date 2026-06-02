---
title: CH-benCHmark
linkTitle: "CH-benCHmark"
weight: 20
---

The [CH-benCHmark](https://db.in.tum.de/research/projects/CHbenCHmark/?lang=en) bridges the gap between TPC-C, an OLTP (transactional) benchmark, and TPC-H, an OLAP (analytical) benchmark.

In contrast to many other benchmarks for hybrid workloads, CH-benCHmark runs its analytical queries on the same tables that are updated by the transactional queries.
This especially stresses the database's transaction subsystem as it has to ensure that all queries see a consistent state of the heavily write-contended tables.

## The Dataset

The data set consists of all nine [TPC-C](https://www.tpc.org/tpcc/) tables, and three additional [TPC-H](https://www.tpc.org/tpch/) tables.
It runs all 22 TPC-H queries in a slightly adapted form which uses the TPC-C base tables, ensuring analytical queries depend on the transactional updates of the TPC-C tables.

## Executing the benchmark

CMU's benchmarking tool [BenchBase](https://github.com/cmu-db/benchbase/) comes with a CH-benCHmark configuration and is compatible with PostgreSQL.

{{% steps %}}

### Prepare a CedarDB instance

First start CedarDB [via Docker](../../get_started/install_with_docker).

```shell
docker pull cedardb/cedardb
docker network create benchbase
docker run --network benchbase --name cedardb -e CEDAR_PASSWORD=CorrectTreeBatteryStaple -d --rm cedardb/cedardb
```

### Set up BenchBase

CedarDB requires a slight modification through a dialect, which is maintained [in a fork](https://github.com/cedardb/benchbase/).
Following the [Docker instructions](https://github.com/cedardb/benchbase/#how-use-with-docker), set up BenchBase:

```shell
git clone --depth 1 https://github.com/cedardb/benchbase.git

# Runs both on Linux and MacOS
BENCHBASE_PROFILES=postgres SKIP_TESTS=true ./benchbase/docker/benchbase/build-full-image.sh
```

The benchmark config file specifies the workload parameters.
The configuration below specifies the CH workload with scale factor 100, which is about 10&nbsp;GB of initial data.

The scale factor equals the number of TPC-C warehouses. As a rough guideline, plan for about 300&nbsp;MB of memory per warehouse.
Terminals are concurrent client connections. We suggest up to 10 terminals per CPU core, and no more than one transactional terminal per warehouse to keep contention low.
For this configuration, we recommend an AWS `m8a.4xlarge` instance (16 cores, 64&nbsp;GiB of memory).

```xml {filename="config.xml"}
<parameters>
    <!-- Connection details,  -->
    <type>CEDARDB</type>
    <driver>org.postgresql.Driver</driver>
    <url>jdbc:postgresql://cedardb:5432/postgres?sslmode=disable&amp;ApplicationName=chbenchmark&amp;reWriteBatchedInserts=true</url>
    <username>postgres</username>
    <password>CorrectTreeBatteryStaple</password>
    <isolation>TRANSACTION_REPEATABLE_READ</isolation>
    <reconnectOnConnectionFailure>true</reconnectOnConnectionFailure>
    <batchsize>128</batchsize>
    <scalefactor>100</scalefactor>
    <terminals bench="tpcc">100</terminals>
    <terminals bench="chbenchmark">1</terminals>
    <works>
        <work>
            <warmup>180</warmup>
            <time>300</time>
            <rate bench="tpcc">unlimited</rate>
            <rate bench="chbenchmark">unlimited</rate>
            <weights bench="tpcc">45,43,4,4,4</weights>
            <weights bench="chbenchmark">3, 2, 3, 2, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5</weights>
        </work>
    </works>
    <transactiontypes bench="chbenchmark">
        <transactiontype><name>Q1</name></transactiontype>
        <transactiontype><name>Q2</name></transactiontype>
        <transactiontype><name>Q3</name></transactiontype>
        <transactiontype><name>Q4</name></transactiontype>
        <transactiontype><name>Q5</name></transactiontype>
        <transactiontype><name>Q6</name></transactiontype>
        <transactiontype><name>Q7</name></transactiontype>
        <transactiontype><name>Q8</name></transactiontype>
        <transactiontype><name>Q9</name></transactiontype>
        <transactiontype><name>Q10</name></transactiontype>
        <transactiontype><name>Q11</name></transactiontype>
        <transactiontype><name>Q12</name></transactiontype>
        <transactiontype><name>Q13</name></transactiontype>
        <transactiontype><name>Q14</name></transactiontype>
        <transactiontype><name>Q15</name></transactiontype>
        <transactiontype><name>Q16</name></transactiontype>
        <transactiontype><name>Q17</name></transactiontype>
        <transactiontype><name>Q18</name></transactiontype>
        <transactiontype><name>Q19</name></transactiontype>
        <transactiontype><name>Q20</name></transactiontype>
        <transactiontype><name>Q21</name></transactiontype>
        <transactiontype><name>Q22</name></transactiontype>
    </transactiontypes>
    <transactiontypes bench="tpcc">
        <transactiontype><name>NewOrder</name></transactiontype>
        <transactiontype><name>Payment</name></transactiontype>
        <transactiontype><name>OrderStatus</name></transactiontype>
        <transactiontype><name>Delivery</name></transactiontype>
        <transactiontype><name>StockLevel</name></transactiontype>
    </transactiontypes>
</parameters>
```

### Run the benchmark

With CedarDB running and a BenchBase image, the benchmark is ready to be executed.

```shell
# Run CH-benCHmark with the config file above
docker run -it --rm --network benchbase \
    -v ./config.xml:/tmp/config.xml benchbase-postgres:latest \
    -b chbenchmark,tpcc -c /tmp/config.xml \
    --create=true --load=true --execute=true
```

BenchBase now generates and loads the initial dataset before running the workload query stream.
The initial data loading takes about 5&nbsp;minutes, which can be skipped with `--create=false --load=false` after the first run.

The config specifies a warm-up time of 3&nbsp;minutes to ensure data is cached, and afterward runs the benchmark for 5&nbsp;minutes.

### Results

After the benchmark run, BenchBase prints a detailed report of the workload.
The following is an example run on an AWS [`m8a.4xlarge`](https://instances.vantage.sh/aws/ec2/m8a.4xlarge) instance (16 cores, 64&nbsp;GiB of memory) with a `gp3` EBS volume provisioned with 16,000&nbsp;IOPS and 600&nbsp;MB/s of throughput.

```text
Completed Transactions:
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q1/01                           [     32] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q2/02                           [     15] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q3/03                           [     29] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q4/04                           [     30] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q5/05                           [     53] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q6/06                           [     65] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q7/07                           [     55] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q8/08                           [     51] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q9/09                           [     66] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q10/10                          [     56] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q11/11                          [     39] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q12/12                          [     58] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q13/13                          [     53] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q14/14                          [     70] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q15/15                          [     56] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q16/16                          [     55] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q17/17                          [     45] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q18/18                          [     52] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q19/19                          [     47] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q20/20                          [     55] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q21/21                          [     64] 
com.oltpbenchmark.benchmarks.chbenchmark.queries.Q22/22                          [     67] 
com.oltpbenchmark.benchmarks.tpcc.procedures.NewOrder/23                         [1298162] ********************************************************************************
com.oltpbenchmark.benchmarks.tpcc.procedures.Payment/24                          [1251742] *****************************************************************************
com.oltpbenchmark.benchmarks.tpcc.procedures.OrderStatus/25                      [ 116222] *******
com.oltpbenchmark.benchmarks.tpcc.procedures.Delivery/26                         [ 116839] *******
com.oltpbenchmark.benchmarks.tpcc.procedures.StockLevel/27                       [ 116223] *******

```

The two key CH-benCHmark metrics can be derived from these numbers:

**tpmC** (new-order transactions per minute, the standard TPC-C throughput metric):

```text
1,298,162 NewOrder tx / 300s * 60 = 259,632 tpmC
```

**QphH** (analytical queries per hour, summing all 22 CH query completions):

```text
1,113 queries / 300s * 3600 = 13,356 QphH
```

{{% /steps %}}

### Clean-up

To clean up the running CedarDB container and the Docker network, execute:

```shell
docker rm -f cedardb
docker network rm -f benchbase
```
