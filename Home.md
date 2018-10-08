# Caliber Screening Service
This service is responsible for managing screenings. A screening is an interview with a potential candidate to determine if they would make a good associate. A screening consists of a series of questions that a screener scores. Candidates are also evaluated on their soft skill abilities.
![ERD Diagram](https://www.lucidchart.com/publicSegments/view/e3740057-d628-4605-a064-68823295d8c9/image.jpeg)

# Documentation
* [Javadoc](https://htmlpreview.github.io/?https://github.com/revaturelabs/tech-screening-service/blob/1805-showcase/doc/index.html)

### How to generate Javadocs
1. Navigate to the project folder with a terminal (Git Bash on Windows)
2. Type `find -name *.java | awk 'BEGIN{ORS=" "}{print}'`
3. Copy the results
4. Type `javadoc -private -d ./doc -author <paste results here>`
	* `-private` will document private members.
	* `-d <path>` will set the path to output the documentation.
	* `-author` will add author information to the documentation.
5. Open index.html in the doc folder.