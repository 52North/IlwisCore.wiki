# Workflows
A workflow composes existing operations and integrates into Ilwis transparently as normal operation. That is, a workflow instance can be used as a normal operation and can also be combined within other workflows. A Workflow can be created as a re-usable processing template or just can be run on pre-defined data to produce certain output.

## More Details
There are two kind of operations:
a) `SingleOperation` and
b) `WorkflowOperation`.

Ilwis ships lots of pre-defined operations, for example resampling, binarymath, etc. Each operation has its own implementation. There is a straight interface so that further operations can be added easily. However, when complex operations and modelling comes into play almost always particular operations may be missing.

Besides implementing custom operations, the Workflow concept gives all needed flexibility to solve any complex spatial-temporal problem by composing existing operations and workflows. The Ilwis UI provides capabilities to create and edit workflows visually.

## Workflow API
A `Workflow` implements the [[OperationMetadata interface|OperationMetadata]], so it integrates into Ilwis transparently. It is responsible to create the formal operation description and registering itself in the `mastercatalog`. The `commandhandler` then sees and can treat a workflow instance just as a normal operation, like for example the predefined `resample` operation. From the workflow's metadata the `WorkflowOperationImplementation` executes the workflow via the `commandhandler`.

A workflow is created as a bi-directed graph (yes, loops are allowed) at the backend. Each operation is described as a `WorkflowNode` with corresponding `WorkflowNodeProperties`. These nodes can be linked via `WorkflowEdges`. An edge links a particular operation output to some particular input of another operation, which can be the same (via ilwis loop/if operations).

There are three different ways to assign input to a workflow node: 

1. assign external data (an explicit input assignment). Required parameters are given an input assignment automatically, either update them or just override
2. linking an operation's output to an operation's input (an implicit input assignment)
3. no assignment at all (optional parameters)

Assigned inputs can take values from the beginning. If this is the case for an input node the workflow treats it as a node with constant input. The input parameter won't be part of the formal syntax of the workflow operation then.

## Example

Here's an example how to create an NDVI caculation (`NDVI=(NIR-VIS)/(NIR+VIS)`) as an Ilwis Workflow:

1. Create `Workflow` instance and set its operation's metadata (`longname`, `keywords`) 

    ```
    OperationResource operation({"ilwis://operations/ndvi"}, itWORKFLOW);
    Ilwis::IWorkflow ndviWorkflow(operation);
    ndviWorkflow->setLongName("NDVI Workflow");
    ndviWorkflow->setKeywords({"operation, workflow, ndvi"});
    ``` 
2. Start adding operations needed to calculate the NDVI. Operations to add, substract or divide raster pixels are implemented by the `BinaryMathRaster` class. A valid executable operation to add two rasters would be for example `binarymathraster(raster1,raster2,add)`. As for each operation the binary operand will be the same, we assign it as constant operation input.

    The actual `OperationImplementation` is identified by its global ilwis `id`, so we add it as node property.

    ```
    QUrl binaryRaster = QUrl("ilwis://operations/binarymathraster");
    quint64 binaryOperationId = mastercatalog()->url2id(binaryRaster, itSINGLEOPERATION);
    
    WorkflowNodeProperties dividentProperties;
    dividentProperties.id = binaryOperationId;
    WorkflowNode ndviDividentNode = ndviWorkflow->addOperation(dividentProperties);
    SPAssignedInputData difference = ndviWorkflow->assignInputData({ndviDividentNode, 2});
    difference->value = "substract"; // constant assignment
    ```

    The `{ndviDividentNode, 2}` is implicit for `InputAssignment`which is a simple `typedef for `std::make_pair(ndviDividentNode, 2)`.

    Do the same to calculate NDVI divident and the actual ratio:

    ```
    WorkflowNodeProperties divisorProperties;
    divisorProperties.id = binaryOperationId;
    WorkflowNode ndviDivisorNode = ndviWorkflow->addOperation(divisorProperties);
    SPAssignedInputData sum = ndviWorkflow->assignInputData({ndviDivisorNode , 2});
    sum->value = "add"; // constant assignment

    WorkflowNodeProperties ratioProperties;
    ratioProperties.id = binaryOperationId;
    WorkflowNode ndviRatioNode = ndviWorkflow->addOperation(ratioProperties);
    SPAssignedInputData ratio = ndviWorkflow->assignInputData({ndviRatioNode, 2});
    ratio->value = "divide"; // constant assignment
    ```
3. Now we want to link the operations to get a workflow calculation


... without input data -> an operation template
... with some input data -> pre-defining inputs
... created metadata
... run workflow
