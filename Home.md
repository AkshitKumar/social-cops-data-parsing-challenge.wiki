# SocialCops Data Parsing Challenge  
## Problem Statement
Go to this link, which is a PDF document with the electoral roll for the District Faizabad in UP: 
164.100.180.82/Rollpdf/AC276/S24A276P001.pdf <br/>
We'd like you to extract data from this roll and present it in a CSV/Excel format to build a base repository of voters in the district.<br/>
Be sure to send us the extracted data and tell us what process (scripts, tools) you used.

## My Approach
Initially this seemed like an easy task by making use of the <a href="https://github.com/euske/pdfminer">pdfminer</a>  module but the encoding for Devanagari script was broken. This was concluded through experimentation and some stack overflow issues. Nonetheless the Epic Numbers could be extracted easily using this.I came across this <a href="https://docs.google.com/document/d/1ZbY7KF4XQfJ7K3VbkcSaLW__sThIlnxcvLVN5nFKSUk/edit">documentation</a> which provided a work around.
<h3> Technique for Parsing the Epic Numbers </h3>
<ul>
<li>Converted the given pdf to an html document and then the parsed the Epic Numbers using the <a href="https://docs.python.org/3/library/re.html"> regex </a> and <a href="https://www.crummy.com/software/BeautifulSoup/bs4/doc/">BeautifulSoup</a> </li>
<li> The resultant html had problems, which resulted in incorrect Epic Numbers being parsed.</li>
<li> The fact that only three sets of Epic Nos. were present (ANB..., GLT.... , UP....) and that too of specific length was used to format the incorrectly obtained Epic Nos.</li>
</ul>
<h3> Polling the Election Commission Website for Data </h3>
<ul>
<li> After the list of Epic Numbers was obtained, UP's Election Commission Website was polled with the Epic Number to extract data.</li>
<li> The value of the different fields are obtained using <a href="https://www.crummy.com/software/BeautifulSoup/bs4/doc/">BeautifulSoup</a> module and written to an excel workbook using <a href="http://openpyxl.readthedocs.org/en/2.3.3/tutorial.html"> openpyxl </a> module.</li>
<li> Since the data was directly being written, no special encoding modules were required.</li>
</ul>
<h3> Cleaning up of Data using Excel </h3>
<ul>
<li>Duplication of data occurred because certain epic numbers were extracted twice and no check/rectification was done in the script.</li>
<li> Since it could be handled pretty trivial, duplicates copies were removed using the Remove Duplicate option present under the Data Tab in Microsoft Excel. </li>
</ul>
<h3> Performance/Efficiency Analysis </h3>
<ul>
<li> Since the data was being polled from a website, performance was highly subjective to the internet connection.</li>
<li> The Election Commission didn't have data for certain Epic Number and hence they were discarded and not kept in the final Excel File. </li>
<li> Due to the absence of data regarding certain Epic Number, the obtained excel sheet is approximately 95% accurate.</li>
</ul>
