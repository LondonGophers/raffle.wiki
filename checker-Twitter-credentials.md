To use the [`checker`](https://github.com/go-london-user-group/raffle/tree/master/checker) you will need Twitter API credentials, and for that you need to [apply for a Twitter Developer account](https://developer.twitter.com/en/apply-for-access).

When we, London Gophers, were applying for an account, we were asked to justify our reasons. A proposed justification can be found [below](#Meetup-Twitter-Developer-Justification), as can [our original justification](#Original-London-Gophers-Twitter-Developer-Justification) to Twitter.

Once you have an account you will need to create an app. See [our template](#Twitter-App-Template) for an idea on what to put in each field. 

### Meetup Twitter Developer Justification

> We are `*MEETUP_NAME*` (`*TWITTER_HOMEPAGE*`), a volunteer-run, non-profit based in `*MEETUP_LOCATION*`. We hold `*MEETUP_PERIOD*` meetups for people interested in the Go programming language. Our events are free and open to all, and we cover our costs through sponsors.
> 
> One of our sponsors is JetBrains (https://www.jetbrains.com) who kindly support our community by providing a number of free licenses each month. Indeed they do this for many Go meetups around the world.
> 
> To be as fair as possible in awarding these licenses we invite our members to enter a fun raffle using https://github.com/go-london-user-group/raffle. The `checker` command validates Twitter-based entries using our mentions timeline; this application requires Twitter API credentials. For more details on the `checker` application, please see FFFFF (which also gives details of the original request made by [London Gophers](https://gophers.london)).
> 
> Hence we are applying here for a Twitter Developer account.

### Original London Gophers Twitter Developer Justification

Copied here for reference:

> We are London Gophers (https://gophers.london), a volunteer-run, non-profit based in London, UK. We hold monthly meetups for people interested in the Go programming language. Our events are free and open to all, and we cover our costs through sponsors.
> 
> One of our sponsors is JetBrains (https://www.jetbrains.com) who kindly support our community by providing a number of free licenses each month. Indeed they do this for many Go meetups around the world.
> 
> To be as fair as possible in awarding these licenses we have created a simple Twitter-based raffle application:
> 
> https://gophers.london/raffle/
> 
> During the meetup, we announce a secret code that is valid for the duration of the meetup; attendees (or those following our live-stream on YouTube) enter their Twitter handle and this code into the raffle app, and then "Tweet" their entry (which is a sha256 encoded combination of the two). For example:
> 
> https://twitter.com/leonarth/status/1128764474419290112
> 
> As with all of our material, the code for the raffle application is open source:
> 
> https://github.com/go-london-user-group/raffle
> 
> At the moment we validate entries into a meetup raffle by manually copying-pasting any entries from either a Twitter-based search in the browser, or by using something like Tweetdeck, and then using 
> 
> https://godoc.org/github.com/go-london-user-group/raffle/checker
> 
> But this process is manual. 
> 
> We would like our checker app to be a Twitter API client, able to pull the search results automatically. The search would be very simply be:
> 
> * all mentions of @LondonGophers 
> * between a start and end time
> * that are of the format "Hey @LondonGophers, please enter me into the @jetbrains raffle! <SOME HASH> #LondonGophers"
> 
> Some other Go meetups around the world have expressed interest in our raffle application; so it might be that in the future, they will also want to use the raffle app but also the Twitter API-based checker to verify entries into their respective raffles. For now, however, the immediate requirement is to be able to search for entries that mention @LondonGophers 
> 
> Many thanks and please let me know if you have any further questions,

### Twitter App Template

Once you have a developer account, you will need to create an app in order to generate credentials. You might like to use the following as a template:

* App Name: rafflechecker
* Description: Check entries to a Twitter-based raffle, where entries were created using `*RAFFLE_URL*`
* Website URL: `*TWITTER_HOMEPAGE*`
* Sign in with Twitter: Disabled
* Callback URL: None
* Terms of service URL: None
* Privacy policy URL: None
* Organization name: None
* Organization website URL: None
* App usage: We have created a simple Twitter-based raffle application for our meetup: `*RAFFLE_URL*`. We announce a secret code that is valid for the duration of the meetup; attendees enter their Twitter handle and this code into the raffle app, and then "Tweet" their entry (which is a sha256 encoded combination of the two). rafflechecker will be used to validate entries into the raffle