Mobvista support postback for publishers. To make it work, you need:
*  Campaign clickURL (provided by Mobvista)
*  Your postbackURL

postback=base64(postbackURL)
Final URL: trackurl&postback=base64(postbackURL)

Example:

clickURL=http://127.0.0.1/adn_net/click?token=54f6a22273a9f6580a000981&
sign=aAavDASV4a06225f&timestamp=1425449503&cid=2138&aid=1

postbackURL=
http://postback.xxx.com/postback/mobvista?token={token}&info={info}

Final URL：
http://127.0.0.1/adn_net/click?token=54f6a22273a9f6580a000981&sign=aAav
DASV4a06225f&timestamp=1425449503&cid=2138&aid=1&postback=base
64(http://postback.xxx.com/postback/mobvista?token={token}&info={inf
o})

Mobvista will call this URL and notify you when you get installs. All the
parameters you sent to us will be post back to you.