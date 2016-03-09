* 2016/03/09
  * Content negotiation
    * The Web Architecture and formats
    * The media type concept and media type identifiers
      * [IANA media type registry](http://www.iana.org/assignments/media-types/media-types.xhtml)
    * The HTTP `Accept` header
  * Web API media type formatters
    * The [JSON media type formatter](https://msdn.microsoft.com/en-us/library/system.net.http.formatting.jsonmediatypeformatter(v=vs.118).aspx)
  * Representation design
    * Representation-first design
    * [Web Linking](https://tools.ietf.org/html/rfc5988)
    * [HAL - Hypertext Application Language](http://stateless.co/hal_specification.html)
    * [Siren](https://github.com/kevinswiber/siren)
    * [Collection+JSON](http://amundsen.com/media-types/collection/)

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