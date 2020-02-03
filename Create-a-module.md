# 1. First what you need, the bots to do.
In this example we will create a module for changing the profile image of the each account. The page 'http://steamcommunity.com/actions/GameAvatars/' have a collection off image from game's that the locked in accout have.
# 2. What actions need to be none
1. Enter page 'http://steamcommunity.com/actions/GameAvatars/'
2. Click a image
3. Submit profile image.
# 3.  What happens behind the scene
1. Enter 'http://steamcommunity.com/actions/GameAvatars/' get the html off the page.
2. each image is just a normal link to a other page
3. the submit is a formular, that send a Post request, to the games url  like 'https://steamcommunity.com/games/TF2/selectAvatar', this data 'selectedAvatar, sessionid'.
# 4. What do we need
1. Load 'http://steamcommunity.com/actions/GameAvatars/', and get html content
2. get a url for a avatar.
3. load that url
4. get form data. 'action' and input name 'selectedAvatar'
5. send post to the 'action' from 4. and 'selectedAvatar' from 4. and 'sessionid' that the module give you
# 5. the code
1. add default data to module
`module.exports = function(steamClient, RequestCommunity, RequestStore, SessionID, options, callback){
	//for next step
};`
2. now we need to load the first page:
`
module.exports = function(steamClient, RequestCommunity, RequestStore, SessionID, options, callback){
	var url = "http://steamcommunity.com/actions/GameAvatars/";
    RequestCommunity.get({uri: url}, function(error, response, body) {
		//for next step
	})
};
`
Here the body tag, have the html of the hole page. 
3. we need at way to easy read the page, and find what we need. We do that using npm module 'cheerio' that is like Jquery. That way we can use Jquery to finde a random image, and get the url.
 each image have class 'oggAvatar' that way we just need to find a random one, of the tags.
`
var cheerio = require('cheerio');
module.exports = function(steamClient, RequestCommunity, RequestStore, SessionID, options, callback){
    var url = "http://steamcommunity.com/actions/GameAvatars/";
    RequestCommunity.get({uri: url}, function(error, response, body) {
        var $ = cheerio.load(body); // load hole page info jquery $
        var avatarIndex = Math.floor(Math.random() * ($(".oggAvatar").length - 1)); // get a random index of all the elements whit class 'oggAvatar'
        var gameAvatarUrl = $(".oggAvatar").eq(avatarIndex).find("a").attr("href"); // get the url for the random element
    });
}
`
