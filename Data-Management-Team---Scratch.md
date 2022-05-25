This is a scratch page for tracking links, questions, etc...

* [Test server link](https://ncbiinsights.ncbi.nlm.nih.gov/2022/03/24/test-server-pubmed-api/)
* Direct API vs. using E-Utilities
* [Entrez Programming Utilities Help](https://www.ncbi.nlm.nih.gov/books/NBK25501/)

## Datasets of interest

* [Medical Subject Headings (MeSH)](https://www.nlm.nih.gov/databases/download/mesh.html)
* [MetaMap](https://lhncbc.nlm.nih.gov/ii/tools/MetaMap.html)
* Census race and ethnicity by name
  * [Python Package for Ethnicity Classification](https://pypi.org/project/ethnicolr/)
  * [Python Tutorial for Gender Classification](https://python.engineering/python-gender-identification-by-name-using-nltk/)
* Potential sources of demographic data for baselines
  * [AAMC](https://www.aamc.org/data-reports/students-residents/report/facts) for US Medical School Gender & Race/Ethnicity
  * [Nature Index](https://www.natureindex.com/annual-tables/2021/institution/academic/all) (US and International) for Country and Institution
  * Nature index for institutions: https://www.natureindex.com/annual-tables/2021/institution/academic/all
  * [CIA](https://www.cia.gov/the-world-factbook/field/ethnic-groups/) for International Ethnic Groups
  * <https://www.zippia.com/researcher-jobs/demographics/> - some random site found by googling

## Tasks

* [x] Investigate and pick API for PMIDs (Brian and Caroline)
* [x] Write PMIDs of Bestmatch and pub sort into CSVs (Brian and Caroline)
* [x] Download content from PMIDs (Brian, Shruthi and Alex)
* [x] usable jupyter notebook 
* [x] investigate how to pull out author gender/race (Brooks and Ben)
* [] Get fields from Pubmed XML (Brian, Shruthi and Alex)
* [] Find derived attributes from Pubmed (Shruthi and Alex)
* [] How to present author gender/race for search results (Group, Brooks and Ben) --> maybe a bell curve
* [] How do we summarize attributes for search results (Group, Caroline, Shruthi and Alex)
* [ ] investigate https://icite.od.nih.gov
* [ ] Explore query dataset on AWS in pandas (Alex and Shruthi)

## Notes

* E-Utilities Notes
  * Example queries using the search parameters of our interest
    * Regular GUI search, 10 results, sort by best match, page 1 - https://pubmed.ncbi.nlm.nih.gov/?term=asthma
    * Regular GUI search, 10 results, sort by best match, page 2 - https://pubmed.ncbi.nlm.nih.gov/?term=asthma&page=2
    * Preview eutils api call, 10 results, sort by best match, page 1 - https://eutilspreview.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=asthma&sort=relevance&retmax=10
    * Preview eutils api call, 10 results, sort by best match, page 2 - https://eutilspreview.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=asthma&sort=relevance&retmax=10&retstart=10
    * Regular GUI search, 10 results, sort by publication date, page 1 - https://pubmed.ncbi.nlm.nih.gov/?term=asthma&sort=pubdate
    * Regular GUI search, 10 results, sort by publication date, page 2 - https://pubmed.ncbi.nlm.nih.gov/?term=asthma&sort=pubdate&page=2
    * Preview eutils api call, 10 results, sort by publication date, page 1 - https://eutilspreview.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=asthma&sort=pubdate_desc&retmax=10
    * Preview eutils api call, 10 results, sort by publication date, page 2 - https://eutilspreview.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=asthma&sort=pubdate_desc&retmax=10&retstart=10
* XML to JSON parser python script that Travis told us about - <https://github.com/thoppe/bibcodex/blob/main/bibcodex/api/pubmed_parser/medline_parser.py> ; I think this is really from <https://github.com/titipata/pubmed_parser> / <https://pypi.org/project/pubmed-parser/>

## Papers someone mentioned

* [The gender of first and last authors was assessed based on the US Social Security Administration infant name database from 1932 to 2020.](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2790108)
* [Gendered Authorship and Demographic Research: An Analysis of 50 Years of Demography](https://pubmed.ncbi.nlm.nih.gov/27401304/)
* [Association of Author Gender With Sex Bias in Surgical Research](https://pubmed.ncbi.nlm.nih.gov/29590329/)