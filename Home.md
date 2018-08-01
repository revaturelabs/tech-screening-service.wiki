# Caliber Screening Service
This service is responsible for managing screenings. A screening is an interview with a potential candidate to determine if they would make a good associate. A screening consists of a series of questions that a screener scores. Candidates are also evaluated on their soft skill abilities.
![ERD Diagram](https://i.imgur.com/xptIX73.png)

# Major Differences from Hydra
Our goal was to eliminate service to service communication. 
* Question Score Service functionality has been consumed.
* Trainee has been changed to Candidate and is persisted in the service.
* No messaging queues.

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