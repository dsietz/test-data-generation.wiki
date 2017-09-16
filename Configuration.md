### General Configuration
All configuration files are in YAML format.

> #### Data Algorithm Creator
**__data-algorithm-creator__**
<dl><dt>data-source</dt><dd>Define the how to retrieve the sample data that will be analyzed to create the algorithm. The supported data sources are:
<ul>
<li>delimited string</li>
<li>file (csv)</li>
<li>relational database (MySQL)</li>
<li>RESTful endpoint (JSON)</li>
</ul>
</dd></dl>

> delimited string

| attribute | description |
| --------- | ----------- |
| delimiter | the character used to separate the values int eh concatenated string |
| value     | the concatenated string of data values |

> file

| attribute | description |
| --------- | ----------- |
| ext       | the file extension (options: csv) |
| path      | the directory path including file name (without extension) where the data file is located | 

### Logging