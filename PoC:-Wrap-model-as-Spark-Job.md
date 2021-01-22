### Context and scope

This PoC is part of a broader project that focuses on the development of a machine learning platform in which we incorporate lessons learned from productionalizing machine learned models in various contexts. Ideally, this platform should offer tooling and platform components to unify a local workflow of data scientists with CI/CD best practices from the software engineering field.

In essence, this platform ought to consist of three pillars:
* **nervosum-cli** - A commandline tool to wrap trained ML-models in a docker image.
* **nervosum-deployer** - A deployment component that can be triggered by nervosum-cli to deploy a wrapped model to the platform infrastructure.
* **nervosum-runtime** - The component which interfaces deployed models with the wider IT-landscape. It makes models accessible through HTTP and Kafka

Runtime preferences can vary for a particular model when it comes to inference. In an ideal world, one would seek to reuse a model code across both a request / response and batch setting. The former is something we have tackled on an earlier occasion. This leaves the latter open for action.

Throughout this PoC we take on the batch inference runtime and investigate 'if' and 'how' we can wrap a Python predict function such that it can be launched as a Spark job. 

### Goals, non-goals, and assumptions

* Seek to wrap a model in a Docker image that submits a batch inference job to a Spark cluster
* Package dependencies (and job) ought to be send along with each Spark submit, respectively
* Solely focus on input data in CSV format and a model in Scikit-Learn format 
* Assume a ‘standard’ set of Spark cluster settings
* Do not seek to tailor this PoC to a Spark cluster running on one of the three Cloud platforms

### Actual design and paths considered

In order to take on this PoC, an environment had to be created that resembles the day-to-day world as much as possible. Accordingly, one requires a separate Spark cluster and an instance that submits a Spark job to this cluster. In absence of an external Spark cluster to reach out to, we sought to create a local cluster.

When it comes to this ‘local’ route there are two alternatives, being **1) a local cluster in ‘stand-alone’ mode** or **2) a containerized cluster**. For the sake of portability and efficiency, we opted for the latter. Along this approach, the container that submits the job can be included in a [Docker compose YAML](https://github.com/nervosum/proof-of-concepts/blob/spark_test_guido/2-spark-job/docker-compose.yml) next to the master and worker container. So the overall steps are as follows:

* Build job, master and worker images
* Run containers per images defined in the previous step in the following order:
  * Spin up containerized Spark cluster (1 master and 1 worker node)
  * Run job container along path to input data, job and model, but only once the master and worker node are ready 

*Specifying the job at hand*

Per the above, we want to do distributed batch inference on a Scikit-Learn model trained on the Iris dataset. For this we crafted a [Python job](https://github.com/nervosum/proof-of-concepts/blob/spark_test_guido/2-spark-job/jobs/job.py) that:
* loads the model (in Scikit-learn format)
* reads the input data (in CSV format)
* does a batch prediction along a User-Defined Function tailored to the Scikit-Learn model
* exports the predictions in CSV format

Any preprocessing steps that are to be applied to the input data are outside of the scope of this PoC. In other words, we assume the input data is ready to be submitted to the model for inference.

*Input data availability*

In order to have the cluster process this job in orderly fashion, the input data has to be available on the exact same location on the master, worker and submission container. In order to meet this requirement, we opted for a shared volume containing our input data that is mounted to each of the containers.

*Dealing with library dependencies*

Along the way we learned that dealing with library dependencies of your Spark job can be a daunting task. Especially, when dealing with Python packages that have binary dependencies (such as Scikit-Learn and NumPy). 

At the outset, you can only send pure Python-based library dependencies along with your job submit. In turn, Spark ensures that these libraries are installed across the master and workers nodes. However, in case of packages with binary dependencies this doesn’t work. You have to make sure that they are pre-installed on the master and its workers. This in a way restricts the flexibility of our solution as this requires amendments of the master and worker images each time a non-pure Python based library comes into play.


## Brain dump

# Excuting a python model as a spark job

Setting up a remote environment for developing a predictive model can be quite time consuming.
The data needs to be there and the right packages and tooling must be installed.
Like software engineers, data scientists therefore often tend to prefer a local workflow.
Gather the data available for the model, open a jupyter notebook and start the feature engineering and model training process.

Some of these models need to run as spark jobs in the end.
This can be due to infrastructure choices or due to the volume of data that needs to be processed.
The question we try to answer in this PoC therefore is: what is a good way to get from a locally trained model to proper spark-job?

## Motivation (?) - Investigate Michelangelo PyML

How do they solve this isue?
What are the constraints (e.g. where are deps installed)
TODO: Move to introduction


## Attempt 1 - Using PySpark

Relevant sources:
* https://medium.com/@SSKahani/pyspark-applications-dependencies-99415e0df987
* https://www.python.org/dev/peps/pep-0273/
* https://stackoverflow.com/questions/44248393/why-is-the-import-of-so-files-from-zip-files-disallowed-in-python

The first attempt is to isolate model loading and the predict function.
The advantage of this approach is that a model can contain arbitrary user code.
Let's say we have the following structure:

```
/project
  /model
    load.py   # def load() => None
    model.py  # def predict(features: Map) => Map 
```

Both the load and the predict functions can do whatever is needed in the context of making a prediction.
Feature pre-processing, prediction post-processing, recording model specific meta data, etc.

Open question:
* If we install model dependencies on the cluster, we use prediction code that
  depends on e.g. sklearn
* But, if we install this in a specific directory, which we ship through --py-files, python code that uses sklearn fails to execute.

Is the latter due to the fact that `--py-files` are read dynamically and that c-dependencies cannot be loaded?

```
sklearn/__check_build/
  __init__.py
  _check_build.cpython
```

```python
try:
    from ._check_build import check_build  # noqa
except ImportError as e:
    raise_build_error(e)
```

Spark.addPyfyles cannot read cpython files?

TODO: Find the source code location in spark code base that reads in files passed through `--py-files`.
Assumption: JVM process which tries to parse plain text python files -> will therefore fail when parsing any other kind of file (like .so).

```
File f = new File(path.to.file.py)
String s = f.readAll()
pythonInterpreter.parse(s)
```

### Option: PYTHON_PATH
```
PYTHON_PATH=x:$PYTHON_PATH spark-submit main.py
```
Doesn't work as the dependencies are now only available on the drive where the
job is submitted and not on all other nodes in the cluster where it will run.

### Option: Yarn

Yarn offer more options to pass dependencies. 

## Attempt 2 -> other kind of serializaitons

* Bundle.ML?
* Mleap
* ONNX

Do all result in the abbility to writh a JVM spark job?
