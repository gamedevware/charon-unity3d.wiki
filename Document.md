A document is a collection of elements, each of which has a name and a
certain value. Elements' values may be in form of strings, numbers,
documents or references to other documents or lists.

Thus several documents may become a document graph, which can [accessed](Accessing%20Game%20Data%20C%23)
from [generated](Generating%20Source%20Code%20C%23) code.

# Storing documents in files

None of the supported data storage formats (JSON,
Message Pack, BSON, XML) support graphs. Thus the references are
transformed into a two-element documents (Id and DisplayName).

Table-based data formats (e.g. XLSX) do not support
embedded documents. Such documents are placed in their entity tables.
Read section dedicated to data [export](Exporting%20Data)/[import](Importing%20Data) for more
information.
