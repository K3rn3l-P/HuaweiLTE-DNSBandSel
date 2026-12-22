# Huawei LTE Band Selector

JavaScript that you run in your browser, on the web page of a Huawei 4G/5G router, to select LTE bands and watch the signal.

![Router home page with the added panel: signal bars, SET button, signal values, 4G+ indicator and cell details](img1.2.PNG)

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)

## Features

The panel is refreshed every 2.5 seconds, except while bands are being set. Its source is [`HuaweiLTE-DNSBandSel.js`](HuaweiLTE-DNSBandSel.js).

- **Signal:** RSRP, RSRQ, SINR and RSSI, with bars for RSRP and RSRQ. The 5G values appear when the router reports them.
- **Connection:** main band and its download/upload bandwidth, allowed LTE bands, CELL ID, ENB ID, antennas (`INT`/`EXT`) and a `4G+` indicator.
- **Band selection:** the `SET` button chooses the LTE bands, and `Force 4G` restricts the router to 4G.
- **Cell location:** the ENB ID links to the cell on the LTEItaly map.
- **DHCP settings:** shows the subnet mask and DNS fields (`dhcp_mask`, `dhcp_dns`) of the router's DHCP page.

An [older pop-up version](#older-pop-up-version) without a panel is also included.

## Requirements

A Huawei router. Tested devices (E5778 and E5885 come from [ECOFRI/HuaweiLTEBandSelector](https://github.com/ECOFRI/HuaweiLTEBandSelector)):

- B535, B525, B618, B818
- E5778
- E5885 (Global-one egg in Korea)

Any modern browser with JavaScript support should work (the panel also needs `BigInt`). I tested these clients:

- macOS: Safari, Chrome
- iOS: Safari
- Windows 10: Firefox, Edge, Chrome (Web Console)

## Installation

There is nothing to install: you paste the script into the browser console.

1. Open your router page (for example `192.168.8.1`).
2. Log in to your device.
3. On the home page, open the console (F12), then copy and paste this script.

<details>
<summary>Show the script</summary>

The same code, formatted, is in [`HuaweiLTE-DNSBandSel.js`](HuaweiLTE-DNSBandSel.js).

```javascript
javascript:ftb();function currentBand(){1!=suspend&&($("#dhcp_mask").show(),$("#dhcp_dns").show(),$.ajax({dataType:"text",type:"GET",async:!0,url:"/api/device/signal",error:err,success:function(n){for(signal=n,vars=["nrrsrq","nrrsrp","nrsinr","rssi","rsrp","rsrq","sinr","dlbandwidth","ulbandwidth","band","cell_id","plmn"],i=0;i<vars.length;i++)window[vars[i]]=extractXML(vars[i],n),$("#"+vars[i]).html(window[vars[i]]);nrdefined="undefined"!=typeof nrrsrp,$(".e5").toggle(nrdefined),nrdefined&&(setgraph("nrrsrp",nrrsrp,-130,-70),setgraph("nrrsrq",nrrsrq,-16,-3)),setgraph("rsrp",rsrp,-130,-70),setgraph("rsrq",rsrq,-16,-3),mp=cell_id.indexOf("-"),enbid=0<mp?Number(cell_id.substr(0,mp)):(hex=Number(cell_id).toString(16),hex2=hex.substring(0,hex.length-2),parseInt(hex2,16).toString()),$("#enbid").html(enbid),"22201"==plmn&&(plmn="2221"),"22299"==plmn&&(plmn="22288"),"22250"==plmn&&6==enbid.length&&(plmn="22288"),link_lte="https://lteitaly.it/internal/map.php#bts="+plmn+"."+enbid,$("#lteitaly").attr("href",link_lte)}}),getNetmode(),getStatus(),getAntenna())}function getAntenna(){$.ajax({dataType:"text",type:"GET",async:!0,url:"/api/device/antenna_type",error:err,success:function(n){antenna1type=extractXML("antenna1type",n),antenna2type=extractXML("antenna2type",n),"1"==antenna1type?$("#a1").html("EXT"):$("#a1").html("INT"),"1"==antenna2type?$("#a2").html("EXT"):$("#a2").html("INT")}})}function getNetmode(){$.ajax({type:"GET",dataType:"text",async:!0,url:"/api/net/net-mode",error:err,success:function(n){netmode=n,lteband=extractXML("LTEBand",n),$("#allowed").html(_4GType(lteband))}})}function getStatus(){$.ajax({type:"GET",dataType:"text",async:!0,url:"/api/monitoring/status",error:err,success:function(n){status=n,is4gp=1011==extractXML("CurrentNetworkTypeEx",n)?1:0,is4gp?$("#mode").html("4G+").css("color","red"):$("#mode").html("-").css("color","#aaa")}})}function err(n,e,r){alert("Communication Error"),console.log(n),console.log(e),console.log(r)}function extractXML(n,e){try{return e.split("</"+n+">")[0].split("<"+n+">")[1]}catch(n){return n.message}}function setgraph(n,r,t,a){r=parseInt(r.replace("dBm","").replace("dB")),x=(r-t)/(a-t)*100,xs=String(x)+String.fromCharCode(37),e="#"+n+"b",$(e).animate({width:xs}),$(e).html(n.replace("nr","5G - ")+" : "+window[n]),x<50?$(e).css("background-color","yellow").css("color","black"):(85<x?$(e).css("background-color","orange"):$(e).css("background-color","green")).css("color","white")}function _4GType(n){for(data_out="",x=0;x<90;x++)tb=Math.pow(2,x),color=BigInt("0x"+n)&BigInt(tb)?(data_out+="B"+String(x+1)+"+","#686"):"transparent",$("#cb"+String(x+1)).css("background-color",color);return data_out=data_out.replace(/\++$/,""),data_out}function ltebandselection(n){if(mainband=mainband&&null,0==arguments.length){if(null==(e=(e=prompt("Please input LTE bands number, separated by + char (example 1+3+20).If you want to use every supported bands, write 'AUTO'.","AUTO"))&&e.toLowerCase())||""===e)return}else var e=arguments[0];var n=e.split("+"),t=0;if("AUTO"===e.toUpperCase())t="7FFFFFFFFFFFFFFF";else{for(var r=0;r<n.length;r++){if(-1!=n[r].toLowerCase().indexOf("m")&&(n[r]=n[r].replace("m",""),mainband=n[r]),"AUTO"===n[r].toUpperCase()){t="7FFFFFFFFFFFFFFF";break}t+=Math.pow(2,parseInt(n[r])-1)}t=t.toString(16)}if(mainband)return _2ndrun=n,void ltebandselection(String(mainband));suspend=1,$("#t").html("! PLEASE WAIT !").show(),$.ajax({type:"GET",dataType:"text",async:!0,url:"/html/home.html",error:err,success:function(n){var n=n.split('name="csrf_token" content="'),e=n[n.length-1].split('"')[0],r="00";$("#force4g").is(":checked")&&(r="03"),setTimeout(function(){$.ajax({type:"POST",async:!0,url:"/api/net/net-mode",headers:{__RequestVerificationToken:e},contentType:"application/xml",data:"<request><NetworkMode>"+r+"</NetworkMode><NetworkBand>3FFFFFFF</NetworkBand><LTEBand>"+t+"</LTEBand></request>",success:function(n){$("#band").html('<span style="color:green;">OK</span>'),_2ndrun?window.setTimeout(function(){ltebandselection(_2ndrun.join("+")),_2ndrun=!1},2e3):(suspend=0,$("#t").hide(""))},error:err})},2e3)}})}function ftb(){$(".color_background_blue").css("background-color","#456"),$(".headcontainer").hide(),$("body").prepend('<style> #rsrq,#nrrsrq, #rsrp,#nrrsrp, #rssi, #enbid, #sinr,#nrsinr, #cell_id, #band, #allowed, #a1, #a2 {color: #b00; font-weight: strong; } .f {float: left; border: 1px solid #bbb; border-radius: 5px; padding: 10px; line-height: 2em; margin: 5px; } .f ul {margin: 0; padding: 0; } .f ul li {display: inline; margin-right: 10px; } #mode {margin-right: 0 !important; } #enbid {font-weight: bold; text-decoration: underline; } .p {border-bottom: 1px solid #ccc; width: auto; height: 20px; } .v {height: 20px; border-right: 1px solid #ccc; } .sb {padding: 10px; border-radius: 10px; display: inline-block; margin: 10px 0 10px 10px; } #t {color: white; background-color: #888; margin: 10px; padding: 25px; border-radius: 10px; display: none; text-align: center; font-weight: bolder; } .v {padding-left: 20px; } </style> <div class="p e5"> <div class="v" id="nrrsrpb"></div> </div> <div class="p e5"> <div class="v" id="nrrsrqb"></div> </div> <div class="p"> <div class="v" id="rsrpb"></div> </div> <div class="p"> <div class="v" id="rsrqb"></div> </div> <div style="display:block;overflow: auto;"> <div id="t"></div> <div class="f"> <ul> <li><a style="font-weight:bolder;background-color: #448;color:white;padding: 10px;border-radius:10px;" onclick="ltebandselection()">SET</a></li> <li><label>Force 4G</label><input id="force4g" type="checkbox"></li> </ul> </div> <div class="f"> <ul> <li>RSRP:<span id="rsrp"></span></li> <li>RSRQ:<span id="rsrq"></span></li> <li>RSSI:<span id="rssi"></span></li> <li>SINR:<span id="sinr"></span></li> <li>Ant:<span id="a1"></span>/<span id="a2"></span></li> </ul> </div> <div class="f e5"> <ul> <li>5-RSRP:<span id="nrrsrp"></span></li> <li>5-RSRQ:<span id="nrrsrq"></span></li> <li>5-SINR:<span id="nrsinr"></span></li> </ul> </div> <div class="f"> <ul> <li id="mode">Che la banda sia con te! K3rn3l &#9829;</li> </ul> </div> <div class="f"> <ul> <li>ENB ID:<a id="lteitaly" target="lteitaly" href="#"><span id="enbid">#</span></a></li> <li>CELL ID:<span id="cell_id">#</span></li> <li>MAIN:<span id="band"></span>(<span id="dlbandwidth"></span>/<span id="ulbandwidth"></span>)</li> <li>ALLOWED:<span id="allowed"></span></li> </ul> </div>')}mainband=null,_2ndrun=null,suspend=0,status="",netmode="",signal="",version="4.0b",console.log("Code by K3rn3l - p"+version),console.log("type: netmode , signal , status"),window.setInterval(currentBand,2500);
```

</details>

![Browser console under the router home page, with the script pasted in](img1.1.PNG)

## Usage

### Selecting bands

Select `SET` (top left) and enter the bands you want, separated by `+` (for example `1+3+7`). Write `AUTO` to use every supported band.

To restrict the router to 4G, tick `Force 4G` before you send the bands. Otherwise the network mode is set to automatic.

`SET` also overwrites the router's 2G/3G band setting (`NetworkBand` becomes `3FFFFFFF`).

The setting is permanent, even after a reboot, except on routers that [fail to keep it](#troubleshooting). To reset the bands and settings, do a factory reset.

### Choosing the main band

Add `m` to the band you want as main: `m3+7` sets band 3 alone first, then `3+7`. Without `m`, the order of the bands makes no difference.

This raises the chance that band 3 stays the main one: the script makes the router set it first (the best band for us), and the second setting confirms the main band plus the other aggregated ones.

This tip works for me, but it may not work for everyone. LTE router manufacturers always advise keeping the bands on `AUTO`: if you are not sure, proceed at your own risk!

### Finding your cell

Select the number next to `ENB ID` to open your cell location on the map. Remember to create an account on the site!

I use the LTEItaly website. If you prefer another one, replace `https://lteitaly.it/internal/map.php#bts=` in the script.

### Setting subnet and DNS

The script makes the subnet mask and DNS fields visible on the router's DHCP page.

1. Reload the router page (F5).
2. Go to **Advanced > Router > DHCP**.
3. Paste the script into the console (F12) again.

![DHCP page of the router with the subnet mask and DNS server fields, and the console below](img1.3.PNG)

### Raw router responses

While the script is running, type `netmode`, `signal` or `status` in the console to see the last raw response from the router. Have fun!

### Older pop-up version

[`HuaweiLTE-DNSBandSel-old.js`](HuaweiLTE-DNSBandSel-old.js) shows the band and signal in a pop-up and selects bands. `HuaweiLTE-DNSBandSel-old.js` is almost all from [ECOFRI/HuaweiLTEBandSelector](https://github.com/ECOFRI/HuaweiLTEBandSelector). The file only defines the functions: the scripts below also call them.

It differs from the panel:

- It selects bands only from the main page (`/html/home.html`).
- It takes `ALL`, not `AUTO`, for every band.
- It does not support the `m` prefix.
- It always sets the router to 4G only.

Open your router page, log in and run one of these scripts. If you save it as a bookmark, you can use it in iOS Safari.

To show the current LTE band and signal (`img2.png` is from [ECOFRI/HuaweiLTEBandSelector](https://github.com/ECOFRI/HuaweiLTEBandSelector)):

![Pop-up on the router page showing RSRQ, RSRP, SINR, bandwidth and EARFCN](img2.png)

<details>
<summary>Show the script</summary>

The functions, formatted, are in [`HuaweiLTE-DNSBandSel-old.js`](HuaweiLTE-DNSBandSel-old.js).

```javascript
javascript:currentBand();function currentBand(){$.ajax({type:"GET",async:true,url:"/api/device/signal",error:function(request,status,error){alert("Signal Error:"+request.status+"\n"+"message:"+request.responseText+"\n"+"error:"+error)},success:function(data){var report="";report=report+"RSRQ/RSRP/SINR :"+extractXML("rsrq",data)+"/"+extractXML("rsrp",data)+"/"+extractXML("sinr",data);report=report+"\nBand : "+extractXML("band",data)+" - "+extractXML("dlbandwidth",data);report=report+"\nEARFCN : "+extractXML("earfcn",data);alert(report)}})}function extractXML(tag,data){try{return data.split("</"+tag+">")[0].split("<"+tag+">")[1]}catch(err){return err.message}}function ltebandselection(){if(arguments.length==0){var band=prompt("Please input desirable LTE band number. If you want to use multiple LTE bands, write down multiple band number joined with '+'. If you want to use every supported bands, write down 'ALL'. (Ex. SKT 1+3+5+7 / KT 1+3+8 / LG U+ 1+5+7)","ALL");if(band==null||band===""){return}}else var band=arguments[0];if(!window.location.href.includes("/html/home.html")){alert("You can use this function only in main page.");return}else{var bs=band.split("+");var ltesum=0;if(band.toUpperCase()==="ALL"){ltesum="7FFFFFFFFFFFFFFF"}else{for(var i=0;i<bs.length;i++){ltesum=ltesum+Math.pow(2,parseInt(bs[i])-1)}ltesum=ltesum.toString(16);console.log("LTEBand:"+ltesum)}$.ajax({type:"GET",async:true,url:"/html/home.html",error:function(request,status,error){alert("Token Error:"+request.status+"\n"+"message:"+request.responseText+"\n"+"error:"+error)},success:function(data){var datas=data.split('name="csrf_token" content="');var token=datas[datas.length-1].split('"')[0];setTimeout(function(){$.ajax({type:"POST",async:true,url:"/api/net/net-mode",headers:{__RequestVerificationToken:token},contentType:"application/xml",data:"<request><NetworkMode>03</NetworkMode><NetworkBand>3FFFFFFF</NetworkBand><LTEBand>"+ltesum+"</LTEBand></request>",success:function(nd){alert(nd)},error:function(request,status,error){alert("Net Mode Error:"+request.status+"\n"+"message:"+request.responseText+"\n"+"error:"+error)}})},2e3)}})}}
```

</details>

To select LTE bands (`img1.png` is from [ECOFRI/HuaweiLTEBandSelector](https://github.com/ECOFRI/HuaweiLTEBandSelector)):

![Pop-up on the router page asking for the LTE band numbers, with ALL as the default](img1.png)

<details>
<summary>Show the script</summary>

The functions, formatted, are in [`HuaweiLTE-DNSBandSel-old.js`](HuaweiLTE-DNSBandSel-old.js).

```javascript
javascript:ltebandselection();function currentBand(){$.ajax({type:"GET",async:true,url:"/api/device/signal",error:function(request,status,error){alert("Signal Error:"+request.status+"\n"+"message:"+request.responseText+"\n"+"error:"+error)},success:function(data){var report="";report=report+"RSRQ/RSRP/SINR :"+extractXML("rsrq",data)+"/"+extractXML("rsrp",data)+"/"+extractXML("sinr",data);report=report+"\nBand : "+extractXML("band",data)+" - "+extractXML("dlbandwidth",data);report=report+"\nEARFCN : "+extractXML("earfcn",data);alert(report)}})}function extractXML(tag,data){try{return data.split("</"+tag+">")[0].split("<"+tag+">")[1]}catch(err){return err.message}}function ltebandselection(){if(arguments.length==0){var band=prompt("Please input desirable LTE band number. If you want to use multiple LTE bands, write down multiple band number joined with '+'. If you want to use every supported bands, write down 'ALL'. (Ex. SKT 1+3+5+7 / KT 1+3+8 / LG U+ 1+5+7)","ALL");if(band==null||band===""){return}}else var band=arguments[0];if(!window.location.href.includes("/html/home.html")){alert("You can use this function only in main page.");return}else{var bs=band.split("+");var ltesum=0;if(band.toUpperCase()==="ALL"){ltesum="7FFFFFFFFFFFFFFF"}else{for(var i=0;i<bs.length;i++){ltesum=ltesum+Math.pow(2,parseInt(bs[i])-1)}ltesum=ltesum.toString(16);console.log("LTEBand:"+ltesum)}$.ajax({type:"GET",async:true,url:"/html/home.html",error:function(request,status,error){alert("Token Error:"+request.status+"\n"+"message:"+request.responseText+"\n"+"error:"+error)},success:function(data){var datas=data.split('name="csrf_token" content="');var token=datas[datas.length-1].split('"')[0];setTimeout(function(){$.ajax({type:"POST",async:true,url:"/api/net/net-mode",headers:{__RequestVerificationToken:token},contentType:"application/xml",data:"<request><NetworkMode>03</NetworkMode><NetworkBand>3FFFFFFF</NetworkBand><LTEBand>"+ltesum+"</LTEBand></request>",success:function(nd){alert(nd)},error:function(request,status,error){alert("Net Mode Error:"+request.status+"\n"+"message:"+request.responseText+"\n"+"error:"+error)}})},2e3)}})}}
```

</details>

## Troubleshooting

### Settings are not kept

Some routers fail to keep the settings. This can depend a lot on the antenna (log-periodic or another type), on the router itself, on the location and so on.

So I always recommend buying a router that allows BTS settings, for example:

- Mikrotik Chateau 12
- Huawei B2368
- and many others

## Credits

Thanks to:

- [0xAA/Huawei_Tool](https://github.com/0xAA/Huawei_Tool)
- [ECOFRI/HuaweiLTEBandSelector](https://github.com/ECOFRI/HuaweiLTEBandSelector): source of `HuaweiLTE-DNSBandSel-old.js`, `img1.png`, `img2.png` and `sample.png`
- [LTEItaly](https://lteitaly.it/): the cell map opened from `ENB ID`
