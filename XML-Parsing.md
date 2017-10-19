In order to parse the XML file : 

var parser = require('xml2json');
var fs = require('fs')


function converToJson(xml){
 
    //var xml = "<foo attr=\"value\">bar</foo>";
    console.log("input -> %s", xml)
     
    // xml to json 
    var json = parser.toJson(xml);
    console.log("to json -> %s", json);
     
    // json to xml 
    //var xml = parser.toXml(json);
    //console.log("back to xml -> %s", xml)   
}


fs.readFile('./1234.xml', 'utf8', function (err,data) {
  if (err) {
    return console.log(err);
  }
  //console.log(data);
  converToJson(data);
}); 



 
