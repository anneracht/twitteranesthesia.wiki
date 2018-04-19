# Readability and social media NLP sentiment

Overall goal is to look for gaps in patient education about peri-op experience.

## NLP for sentiment on twitter +/- social media

### literature review

 - survey/questionnaires already in this area?
 - sentiment on peri-op experience in adults or children? Surgery focussed? Anesthesia focussed? New media? VR? etc

### start with twitter

We have access to the API, research history exists with this platform. However, not as rich as blogs.

 - server access (waiting)
 - python basics (Anne in progress - learn on the job)
 - NLP tutorial (<1wk)
 - Write prototype (1 day)
   - very simple python program to pull relevant tweets and run sentiment analysis on them
 - qualitative analysis of extremely good or bad (1 week)
   - this will be step to determine low-hanging fruit: look for opioid stuff first - good funding opportunity
 - more detailed plan of how to search and extract (1 week)

Questions:
 - emojis? - Brenda has script which assigns "language" ?tokens
 - punctuation as signal?
 - non-English?
 - ask Brenda about sequential related tweets, e.g. all tweets a week after first mention of surgery or anesthesia (ans: this is probably going to be manual).
 - some aspects are always "sentiment negative" e.g. vomiting never good!

Outcomes:
 - number of people AND number of tweets per category
 - categories? Narrow down by qualitative analysis
   - pre- vs post-op
   - nausea, vomiting
   - pain
   - analgesic use, opioid use
   - access to care issues: meds were too expensive? travel to hospital? insurance woes?

References:
 - Scott Cook-Sather, Anesthesiology, tweets/texts during surgery!
## Assess official or semi-official literature designed for peri-op preparation for patients/families.

##

Brenda and Sal conference call 4/5/2018

q1 - twitter vs blogs: twitter API may be suboptimal, but easier to get started
q2 - if we do training, we do get access to 1%. The garden hose data set is on a Hadoop cluster (giant).

recs from Brenda: focus on keywords. "garden hose" is 10% of twitter, of tiny hose of 1%.
***1 way***:
- try to identify parents, e.g. My DD (darling daughter)!
- within that subset - look for references to surgical things, e.g. 'surgery' or 'tonsils'
- analyze based on that subset. maybe ~100 people!? look manually at pre- and intra- and post-op.
- once have these people, we can pull all their public tweets
 - see http://wiki.wwbp.org/ and get started with just SQL queirs. pwd = wwbp222

2 way:
- look for key words in bulk set

3 - PROSPECTIVE - can get more focussed and complete data, e.g. stream maybe relevant tweets for a few months or more.

4 - twitter groups, e.g. "parents who have had tonsillectomy" "snowball recruiting"

***5*** - qualitative review - would be okay to review moderate number (scrape or manual?) on parent/patient blogs. **good for finding keywords***

## bioninformatics meeting comments 4/17/2018

 - Aaron has expert twitter contact at UPenn - will send email address
 - special hashtags relating to specific diseases, e.g. #musculardistrophy, or less obvious. Forming a lexicon of these in anesthesia is a potential secondary research goal.