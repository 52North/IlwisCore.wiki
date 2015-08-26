This class describes the metadata of an operation. The metadata is a mandatory piece of information that the framework needs to find and execute operations. The metatdata contains

<table style="width:500px">
<tr>
  <td>Url</td>
  <td>OperationMetadata is an IlwisObject, so it needs an URL. A metadata object 'lives' in the container ilwis://operations. So for example the  resample operation has the URL : `ilwis://operations/resample`</td> 
</tr>
<tr>
  <td>Description</td>
  <td>A textual description that describes the operation</td> 
</tr>
<tr>
  <td>Syntax</td>
  <td>All ilwis operation can be expressed in terms of a textual expression. This actually the way how it is passed around in the system</td> 
</tr>
<tr>
  <td>Input parameter count</td>
  <td>A (potential variabel) number indicating how many input parameters there are. Ilwis can handle optional parameters</td> 
</tr>
<tr>
  <td>Output parameter count</td>
  <td>A (potential variabel) number indicating how many output parameters there are. Ilwis can handle optional parameters</td> 
</tr>
<tr>
  <td>`0..n` input parameters</td>
<td>
<table>
<tr><td>
name
</td>
<td>
Identifying name for this parameters
</td> 
</tr>
<tr><td>
type
</td>
<td>
Ilwistype of the parameter, can be combination of types
</td> 
</tr>
<tr><td>
description
</td>
<td>
optional description of a parameter
</td> 
</tr>
</table></td> 
</tr>
<tr>
  <td>`0..n` output parameters</td>
<td>
<table>
<tr><td>
name
</td>
<td>
Identifying name for this parameters
</td> 
</tr>
<tr><td>
type
</td>
<td>
Ilwistype of the parameter, can be combination of types
</td> 
</tr>
<tr><td>
description
</td>
<td>
optional description of a parameter
</td> 
</tr>
</table></td> 
</tr>
<tr>
<td>
keywords
</td>
<td>
A list of keywords to categorize the operation
</td>
</tr>
</table>