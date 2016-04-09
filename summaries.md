

* 2016/04/06
  * The ASP.NET Web API processing architecture
    * [Chapter 4. Processing Architecture](http://chimera.labs.oreilly.com/books/1234000001708/ch04.html)

* 2016/04/04
  * ASP.NET Web API action returns and HTTP response messages
    * `HttpResponseMessage`
    * `ObjectContent`
    * Output model classes
    * `IHttpActionResult`
    * void
  * Testing controller actions
  * ASP.NET parameter binding
    * [Chapter 13. Formatters and Model Binding](http://chimera.labs.oreilly.com/books/1234000001708/ch13.html) 


* 2016/03/30
  * Representation design
    * Error representation
      * [Post: "How to fail in HTTP APIs"](https://pfelix.wordpress.com/2015/12/19/how-to-fail-in-http-apis/)
      * [Problem details for HTTP APIs](https://tools.ietf.org/html/draft-ietf-appsawg-http-problem-03)
    * Collection representation
      * Search and item creation templates
      * [Collection+JSON](http://amundsen.com/media-types/collection/)
        * [Collection+JSON example](http://rwcbook12.herokuapp.com/task/)

* 2016/03/28
  * Representation design
    * "Home" representation
      * [Home document for HTTP APIs](https://tools.ietf.org/html/draft-nottingham-json-home-03)
      * [GitHub API Home](https://api.github.com)
  * URI Templates
    * [URI Template RFC](https://tools.ietf.org/html/rfc6570)

* 2016/03/16
  * Representation design
    * Non-safe links
    * HTML forms
    * [Siren](https://github.com/kevinswiber/siren)

* 2016/03/14
  * Representation design
    * Representation-first design
    * [Web Linking](https://tools.ietf.org/html/rfc5988)
    * [HAL - Hypertext Application Language](http://stateless.co/hal_specification.html)
  
* 2016/03/09
  * Content negotiation
    * The Web Architecture and formats
    * The media type concept and media type identifiers
      * [IANA media type registry](http://www.iana.org/assignments/media-types/media-types.xhtml)
    * The HTTP `Accept` header
  * Web API media type formatters
    * The [JSON media type formatter](https://msdn.microsoft.com/en-us/library/system.net.http.formatting.jsonmediatypeformatter(v=vs.118).aspx)
  

* 2016/03/07
  * Conventional routing: templates, defaults and constraints
  * Direct routing ([attribute routing](http://www.asp.net/web-api/overview/web-api-routing-and-actions/attribute-routing-in-web-api-2)
    * action templates
    * controller templates
    * inline constraints
    * names
    * Alternative use of direct routing: [Strathweb.TypedRouting](https://github.com/filipw/Strathweb.TypedRouting)
  * Action resolution
  * HTTP request _method_ and target _URI_
  * URI generation
    * [UrlHelper](https://msdn.microsoft.com/en-us/library/system.web.http.routing.urlhelper(v=vs.118).aspx)
    * [ApiController.Url property](https://msdn.microsoft.com/en-us/library/system.web.http.apicontroller.url(v=vs.118).aspx#P:System.Web.Http.ApiController.Url)
    * [HyprLinkr](https://github.com/ploeh/Hyprlinkr)
    * [DRUM - Direct Rout Uri Maker](https://github.com/pmhsfelix/drum)
  * HTTP response generation
    * Controller options
      * A `HttpResponseMessage` instance - see [Chapter 10 - The HTTP Programming Model](http://chimera.labs.oreilly.com/books/1234000001708/ch10.html)
      * A [`IHttpActionResult`](https://msdn.microsoft.com/en-us/library/system.web.http.ihttpactionresult(v=vs.118).aspx) - see [http://www.asp.net/web-api/overview/getting-started-with-aspnet-web-api/action-results](http://www.asp.net/web-api/overview/getting-started-with-aspnet-web-api/action-results)
      * `void` - `204 No Content`
      * Any other type.
    
* 2016/03/02
  * Creating a self-hosted ASP.NET Web API server
    * [http://chimera.labs.oreilly.com/books/1234000001708/ch03.html](http://chimera.labs.oreilly.com/books/1234000001708/ch03.html)
    * [http://chimera.labs.oreilly.com/books/1234000001708/ch11.html](http://chimera.labs.oreilly.com/books/1234000001708/ch11.html)
    * [OWIN](http://owin.org) 
  * Web API Routing
    * [http://www.asp.net/web-api/overview/web-api-routing-and-actions](http://www.asp.net/web-api/overview/web-api-routing-and-actions)

* 2016/02/29
  * Course introduction - see [wiki](home)
  * [The relevance of Web APIs](https://github.com/isel-leic-daw/1516v-public/blob/master/notes/web-apis.md)