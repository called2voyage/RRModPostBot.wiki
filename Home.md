# RRModPostBot

**RRModPostBot** creates mod posts on a given subreddit.

## Prerequisites

 * Python 3.5+
 * PRAW 6.5+
 * Reddit account with mod privileges on the target subreddit(s)

## Summary

RRModPostBot was intended to be used with [/r/religion](https://old.reddit.com/r/religion), and it is currently hardcoded for that subreddit.

Specifically, it is currently hard-coded to create a single mod post: the weekly "What is my religion?" discussion. RRModPostBot automatically creates this post every Monday and distinguishes it. It keeps track of the date posted, so that the bot can be run at any interval and it will still create only one post on the correct day.

A *praw.ini* file with necessary configuration for "[bot3]" should be placed in the directory from which the script will be called. For more information, see the PRAW documentation for [praw.ini files](https://praw.readthedocs.io/en/latest/getting_started/configuration/prawini.html).

This manual assumes you have access to the RRModPostBot app configuration and reddit account, or that you know how to configure your own. If you do not know how to set this up, consult reddit's [API Access wiki](https://www.reddit.com/wiki/api#wiki_read_the_full_api_terms_and_sign_up_for_usage.).