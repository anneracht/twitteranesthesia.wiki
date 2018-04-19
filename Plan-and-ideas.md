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