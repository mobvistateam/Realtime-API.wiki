<table>
<tbody>
<tr><td><em><b>Parameter</b></em></td><td><em><b>Type</b></em></td><td><em><b>Required?</b></em></td><td><em><b>Description</b></em></td>
<tr><td>sign</td><td>string</td><td>Yes</td><td><b>Mandatory.</b> Uniquely identifies the publisher, which is a 32-bit encryption string. md5(appId+apiKey)<br><b>Example:</b>sign=8b74bgdf992e13e1ef0f70d72a35c6d2</td>
<tr><td>app_id</td><td>int</td><td>Yes</td><td><b>Mandatory.</b> Uniquely identifies which app/site is integrated. ID generated after publisher add an app or site.<br><b>Example:</b>appId=123</td>
<tr><td>client_ip</td><td>string</td><td>No</td><td>The IP address of the device requesting the ad. The parameter is not necessary, but if you pass on it, it must be the public IP, and not a LAN IP. If your execution context is a server, you Should use X_FORWARD_FOR (if present) or REMOTE_ADDR header values you got from the client request.<br>
<b>Example: </b>clientIp=69.41.253.50</td>
<tr><td>image_size</td><td>Int</td><td>No</td><td>image size list, which is limited to the following values:<br>
2: 320x50(banner)<br>
3: 300x250<br>
4: 480x320(horizontal  cover)<br>
5: 320x480(vertical  cover)<br>
<b>Example:</b>imgSize=4</td>
<tr><td>useragent</td><td>string</td><td>No</td><td>The browser's user agent of the device, valid URL-encoded String, highly recommended.<br><b>Example:</b>ua=Mozilla/5.0%20(Linux;%20U;%20Android%204.2.2;%20zh-tw;%20Nexus%207%20Build/JDQ39)%20AppleWebKit/534.30%20(KHTML,%20like%20Gecko)%20Version/4.0%20Safari/534.30</td>
<tr><td>category</td><td>int</td><td>No</td><td>Category of the ads:<br>
1: Game app<br>
2: Utility app<br>
If null, then ads can be game app or utility app<br>
<b>Example:</b>category=1</td>
<tr><td>ad_num</td><td>int</td><td>No</td><td>Number of ads:<br>
Max: 5<br>
Min: 1<br>
<b>Example:</b>adNum=1</td>
<tr><td>ping_mode</td><td>int</td><td>No</td><td>
If ping_mode == 1, two urls will be returned.<br>
1) Click_url: return to us when the user clicks on the ad<br>
2) notice_url: notify us when the user clicks on the ad, but which can accelerate the redirect speed by reducing one jump.<br></td>
</tbody>
</table>

> **IMPORTANT:** All our API parameters are case sensitive. Wrong use of upper or lower case characters in any of the parameters name will cause our ad-server to ignore that parameter completely.

Sample of a request using these parameters:     
http://net.rayjump.com/openapi/ad?appId=1&apiKey=8a44b3df992e13e1ef0f70d72a35c6d2&imgSize=4&clientIp=60.41.253.50&os=android&category=1&ua=Mozilla/5.0%20(Linux;%20U;%20Android%204.2.2;%20zh-tw;%20Nexus%207%20Build/JDQ39)%20AppleWebKit/534.30%20(KHTML,%20like%20Gecko)%20Version/4.0%20Safari/534.30&adNum=1