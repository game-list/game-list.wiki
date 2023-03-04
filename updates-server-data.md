It grabs data from this page :
https://f95zone.to/sam/latest_alpha/latest_data.php?cmd=list&cat=games&page=1

data received are:

`{
   "status":"ok",
   "msg":{"data":[
   {
     "thread_id":141128,
     "title":"Yarinaoshi no Christmas",
     "creator":"Waffle Games",
     "version":"Final",
     "views":4077,
     "likes":1,
     "prefixes":[13,14,18],
     "tags":[75,130,173,259,278,351,535,606,749,817,1111,1507,2209],
     "rating":0,
     "cover":"https:\/\/preview.f95zone.to\/2022\/12\/2265584_1671287482042.png",
     "screens":[],
     "date":"43 mins",
     "watched":false,
     "ignored":false,
     "new":false
    }]}
}`

to decode prefixes and tags it grabs the content of the variable called latestUpdates on the page : https://f95zone.to/sam/latest_alpha/

Once all this is done it sends data to the GL server. Games data are send one by one, in return the server send back a status : created, updated or up to date.
After page one had been parsed if at least one game had been updated then page 2 is parsed, and so on until no game gets an update.
