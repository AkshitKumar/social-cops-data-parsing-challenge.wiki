# SocialCops Data Parsing Challenge  
## Problem Statement
Go to this link, which is a PDF document with the electoral roll for the District Faizabad in UP: 
164.100.180.82/Rollpdf/AC276/S24A276P001.pdf <br/>
We'd like you to extract data from this roll and present it in a CSV/Excel format to build a base repository of voters in the district.<br/>
Be sure to send us the extracted data and tell us what process (scripts, tools) you used.

## My Approach
Initially this seemed like an easy task by making use of the <a href="https://github.com/euske/pdfminer">pdfminer</a>  module but the encoding for Devanagari script was broken. This was concluded through experimentation and some stack overflow issues. Nonetheless the Epic Numbers could be extracted easily using this.I came across this <a href="https://docs.google.com/document/d/1ZbY7KF4XQfJ7K3VbkcSaLW__sThIlnxcvLVN5nFKSUk/edit">documentation</a> which provided a work around.
### Technique for Parsing the Epic Numbers
+ Converted the given pdf to an html document and then the parsed the Epic Numbers using the <a href="https://docs.python.org/3/library/re.html"> regex </a> and <a href="https://www.crummy.com/software/BeautifulSoup/bs4/doc/">BeautifulSoup</a>.
+ The resultant html had problems, which resulted in incorrect Epic Numbers being parsed.
+ The fact that only three sets of Epic Nos. were present (ANB..., GLT.... , UP....) and that too of specific length was used to format the incorrectly obtained Epic Nos.

