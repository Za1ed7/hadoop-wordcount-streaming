# Hadoop Streaming Word Count

## Project Overview

This documentation-focused portfolio project presents University Lab 03, an academic exercise in distributed text processing with Apache Hadoop Streaming and Python Mapper/Reducer programs. It uses original technical screenshots embedded in the lab report as evidence. It does not contain reconstructed executable scripts or a runnable Hadoop environment.

## Objectives

- Understand the basic Hadoop architecture.
- Verify Java and Hadoop installation.
- Configure passwordless SSH access to localhost.
- Start HDFS and YARN.
- Work with files in HDFS.
- Use Hadoop Streaming with Python Mapper and Reducer programs.
- Count word frequencies using MapReduce.

## Environment Documented in the Report

The original report documents the following environment. These are report-era details, not claims about software currently installed or available:

- Java 11
- Apache Hadoop 3.3.6
- HDFS
- YARN
- Python 3
- Hadoop Streaming

## Implementation Workflow

### 1. Verify Java and Hadoop versions

The report records version checks with `java -version` and `hadoop version`. The screenshots show Java 11 and Apache Hadoop 3.3.6.

![Java version verification from the original report](docs/images/01-java-version.png)

![Hadoop version verification from the original report](docs/images/02-hadoop-version.png)

### 2. Connect to localhost with SSH

The report documents checking SSH access to the local host with `ssh localhost` and configuring passwordless local access. The original screenshot shows the SSH command returning to a local shell prompt.

![SSH localhost check from the original report](docs/images/03-ssh-localhost.png)

### 3. Start HDFS and YARN and inspect Hadoop processes

The report says HDFS and YARN were started with `start-dfs.sh` and `start-yarn.sh`, then checked using `jps`. The screenshot shows NameNode, DataNode, SecondaryNameNode, ResourceManager, and NodeManager. It documents the lab session; it does not indicate that these services are running now.

![Hadoop processes shown by jps in the original report](docs/images/04-hadoop-processes-jps.png)

### 4. Create and list the HDFS working directory

The report describes creating `/user/$USER/wordcount` in HDFS and listing it. The screenshot shows the directory listing, including `input.txt` and an `output` directory.

![HDFS WordCount directory listing from the original report](docs/images/05-hdfs-directory.png)

### 5. Upload and inspect the input text

The report states that `input.txt` was uploaded to HDFS. The screenshot shows the file listed in HDFS and its contents displayed with `hdfs dfs -cat`. It does not show the upload command itself.

![HDFS input file listing and contents from the original report](docs/images/06-hdfs-input-file.png)

### 6. Mapper logic

The Mapper screenshot shows a Python program reading standard input line by line, splitting each line into whitespace-separated words, converting each word to lowercase, and emitting the word followed by a tab and `1`. This description follows the screenshot; no standalone Mapper source file is included.

![Python Mapper shown in the original report](docs/images/07-mapper-code.png)

### 7. Reducer logic

The Reducer screenshot shows a Python program reading tab-separated word/count pairs, converting counts to integers, accumulating counts while the word remains the same, and printing each completed word total. It prints the final accumulated word after input ends. No standalone Reducer source file is included.

![Python Reducer shown in the original report](docs/images/08-reducer-code.png)

### 8. Hadoop Streaming output

The report states that Hadoop Streaming was run with `mapper.py` and `reducer.py`. The screenshot shows the resulting HDFS output being displayed with `hdfs dfs -cat`; it does not show the Hadoop Streaming invocation. No command has been reconstructed here.

![Word Count output recorded in the original report](docs/images/09-wordcount-output.png)

## Verified Result Recorded in the Report

The following values are the result recorded in the original report and shown in its output screenshot. They were not generated or rerun during this portfolio preparation.

| Word | Frequency |
| --- | ---: |
| hadoop | 2 |
| is | 2 |
| useful | 1 |
| working | 1 |

## Limitations and Reproducibility

- The original Fedora/Hadoop execution environment is no longer available.
- The original standalone `mapper.py`, `reducer.py`, and `input.txt` files were not found in the accessible project folders.
- The source code is represented by original screenshots from the report; executable scripts have not been reconstructed.
- The project is a documentation and evidence showcase, not a currently reproducible runnable repository.
- No environment was recreated, and no commands were rerun.
- The report documents Hadoop 3.3.6 and Java 11, but the Hadoop Streaming JAR and installation files are not included here.

## Screenshot Privacy Note

The public screenshot copies preserve the original terminal evidence except for opaque, background-matched masks over the account name, host name, and account-specific home/HDFS path text. Commands, code, version output, and Word Count results remain visible. The original university Word report is unchanged.

The university report itself, including its cover, branding, and student identification, is not included in this project.
