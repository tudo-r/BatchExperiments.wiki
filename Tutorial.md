# BatchExperiments Tutorial

A short tutorial designed to introduce a new user to the basic features and terminology of BatchExperiments.

## Experiment Registries

BatchExperiments manages all of the information needed to execute your simulation in a conceptual object known as a *registry*. A registry consists of two parts: a `ExperimentRegistry` object in R, which is the primary method for the user to interact with the registry; and a database on the filesystem where the status and results are collected. We will refer to a generic instance of the R object as a `reg`. When a `reg` is created, it is associated with a filesystem database. The `reg` object can be then deleted and recreated at will, as all of the persistent state of the simulation is stored in the filesystem database, not within R. 

When first setting up a new simulation, use `makeExperimentRegistry` to create a new filesystem database and obtain a `reg` object associated with it. The most immediately relevant parameters of this function are `id`, which is a string used to name the simulation, and `packages` which is a list of names of packages which are required by your simulation code.

    reg <- makeExperimentRegistry(id="myExperiment", packages=c("glm","nlme4"))

NB: There is also a `file.dir` parameter which can be used to provide a path where the filesystem database will be placed. The default value places the database in the `"<id>-files"` directory within R's current working directory.

Once the database is created, the `reg` object can reconstructed (in a later R session, e.g.) with the `loadRegistry` function, by passing it a path to the folder containing the filesystem database.

    reg <- loadRegistry("myExperiment-files")

## Defining Problems

A *problem* is a method for generating a dataset suitable for further analysis. It consists of a `static` object, which does not change across the replications; or a `dynamic` function, which is called on each replication to produce a random dataset; or both.

As an example, we will implement a bootstrap study of simple linear regression models. In bootstrap investigations one resamples the original observations to generate the test data sets. Thus, we can consider the `static` part of the problem to be the original data frame, and the `dynamic` portion of the problem is to produce a vector of indices which can be used to extract the resampled data from the `static` part.

The `dynamic` function can accept an arbitrary set of parameters, which can be used to control the properties of the generated data. The values taken by of most of these parameters will be defined later in a *parameter design*. However, parameters named `static` and `job` are special, and are handled differently: the `static` parameter (if it exists) will always contain the `static` object; while the `job` parameter (if it exists) will contain a special type of `ExperimentJob` object which is unique to each replicate in the simulation. Either of these special parameters may be omitted if it is not required. In particular, the `job` object is rarely necessary.

This function will act as the dynamic part of a bootstrap problem, where the static object is an observed data frame.

    bootstrapRows <- function(static, n, ...){
      sample.int(nrow(static), size=n, replace=TRUE, ...)
    }

Once a problem is defined, it must be added to the registry using the `addProblem` function. As with registries, the `id` parameter should be a unique string which will be used for later reference to the problem. If your problem lacks either a static or dynamic part, that parameter may be omitted.

    addProblem(reg, id="faithful", static=faithful, dynamic=bootstrapRows)

Note that we can study a different observed dataset adding a new problem with a different `static` object.

    addProblem(reg, id="trees", static=trees, dynamic=bootstrapRows)


## Defining Algorithms
An algorithm is a function which transforms a problem instance into some type of result object. The algorithm signature is handled in a similar fashion to the dynamic problem function. Parameters named `job` and `static` work exactly as described in the problem function; the `dynamic` parameter will contain the result of the call to the `dynamic` function; and any other parameters will be supplied via an algorithm parameter design.

This example algorithm function will work with the previously supplied problems to fit a generalized linear model to the static data object, with the rows resampled. It returns a complete model object.

    fitGLM <- function(static,dynamic,...){
      resampled <- static[dynamic,]
      glm(..., data=resampled)
    }

As with a problem, an algorithm must be added to the registry after being defined.

    addAlgorithm(reg,"glmAlgorithm", fitGLM)


## Defining Experimental Designs

Both the problems and the solutions described so far are incomplete, because the functions have parameters which have yet to be defined. For instance, the `bootstrapRows` problem has an explicit parameter `n` which controls the number of observations in the resampled data, while in `fitGLM` it is implied that the `glm()` parameters `formula`, describing the linear model, and the generalized `family` of the error distribution will be supplied through the `...` arguments.

Suppose that for our GLM algorithm we wished to investigate the properties of two linear models crossed with two error families. Such a complete factorial design is the easiest design to construct, but more complicated designs can also be created. First we construct lists containing the desired values of each parameter in the glm algorithm.

    faithfulModels <- c(waiting~eruptions,
                        waiting~eruptions+I(eruptions^2))
    glmFamilies <- c(gaussian, poisson) 

The actual factorial design is created using the `makeDesign` function. The first argument to `makeDesign` is the registry `id` of the algorithm or problem for which we are going to create a parameter design. The `exhaustive` argument is a named list of parameter values from which to construct the factorial design, where the names of the elements in the list will be used as parameter names for the associated values when the algorithm function is called.

    desList <- list(formula=faithfulModels, family=glmFamilies)
    faithGLMdesign <- makeDesign("glmAlgorithm", exhaustive=desList)

For example, the first element of the resulting design will produce calls to glm such as
   
    glm(formula=waiting~eruptions,family=gaussian,data=resampled)

A design for a problem is constructed in the same manner. In our case the only parameter in the problem is `n`, the resampled dataset size. We will explore three different values for this parameter.

    faithBootDesign <- makeDesign("faithful", exhaustive=list(n=c(50,100,200)))     

We now have a complete description of the problem and algorithm combinations we wish to explore. We can now add these `jobs` to the registry.

    addExperiments(reg, prob.designs=faithBootDesign, 
                        algo.designs=faithGLMdesign, repls = 500)

After submitting this command, the registry will be ready to generate and analyze 500 problem replicates under all  combinations of design parameters. However, it will not begin execution of the jobs until instructed to.


## Submitting Jobs

    submitJobs(reg)

### ClusterFunctions

## Manipulating Results

    getRegParams <- function(job,res){
      x <- as.list(coef(res))
      names(x) <- paste("b",seq_along(x)-1,sep="") #b0,b1,...
      x
    }
    res <- reduceResultsExperiments(reg, fun=getRegParams)
