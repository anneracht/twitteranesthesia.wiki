Todo:

 - Generate a modest number of example searches of interest and get numbers of hits.
 - Manually review a few messages to see how good these queries are on their own or in combination.
 - Record results of these (slow?) steps as you go along.
 - JW to ask Brenda about Garciella before contacting her!
 - collate best results, combine with Brenda suggested plan, and email contact.

Maybe todo, if our rough plan is given green light:
 - collaborate with Clyde Matava in Toronto, UK, Malaysian and Singaporean co-authors for multi-national, multi-lingual angle. (I think keeping it in English will be a much easier start...)
 - agree final list of search terms (and search strategy).
 - write python code to generate SQL queries which match the search terms, and `INSERT` them into our own database
 - at this point, or even earlier, we may have to use NLP tools, e.g. to conjugate and decline words: we don't want to manually convert words like "pain" to "painful", "painfully", etc.: standard software should do this for us.
 - this is also where we need twitter expertise for dealing with issues like emoticons, hashtags, etc.
 - Following Brenda's suggestion:
   - identify patients or parents of patients. (and relatives, friends?)
   - manually review results to look for patterns around a possible surgical event
   - look for any opportunities to automate this: we do **not** want to be manually reviewing everything. A much slicker paper will automate over a large number of data points, and have some manual validation.
 - subgroup tweets by trial and error? I don't think we can pre-specify this because there is so much uncertainty in what we will find, and we do want to close in on a _specific_ set of search terms.
 - apply sentiment analysis on each sub-group

## Sub-groups

These will somewhat depend on exploration, but here are some ideas:

 - country (USA, UK, Canada, other English dominant countries), other (in English), other (not English)
 - language, not necessarily concordant with the country, nor accurate, esp if English mixed with other lang.
 - year
 - definitely positive, definitely negative, or indeterminate sentiment
 - patient themselves
 - parents
