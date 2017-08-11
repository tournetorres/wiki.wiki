 [<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

# Subdomains

## What is it?

* Web addresses created by adding a third-level domain to your existing domain name. 
* a division or alias of your domain that can be used to organize your existing website into a separate site. 
* Typically used if there is content that is distinct from the rest of the site. 
* indicated by the section to the left of the root URL. 
    * For example - blog.examplesite.com and shop.examplesite.com are subdomains of www.examplesite.com.

* The Domain Name System (DNS) has a tree structure or hierarchy, with each non-RR (resource record) node on the tree being a domain name. 
* A subdomain is a domain that is part of a larger domain
* the only domain that is not also a subdomain is the root domain.
*  Per RFC 1035, each DNS label can contain up to 63 characters, as long as the whole domain name does not exceed a total length of 255 characters
   
# Subdirectories

## What is it?

 * part of the url that houses a specific subset of content. 
 * Individual directories are located to the right of the domain.
    * Example: www.examplesite.com/blog or www.examplesite.com/shop

# Domains

## Top-Level Domains (TLDs)

* top-level domains (TLDs) such as com, net and org are the highest level of domain names of the Internet. 
* top-level domains form the DNS root zone of the hierarchical Domain Name System. Every domain name ends with a top-level domain label.

* When the Domain Name System was devised in the 1980s, the domain name space was divided into two main groups of domains. 
* The country code top-level domains (ccTLD) were primarily based on the two-character territory codes of ISO-3166 country abbreviations. 
* a group of seven generic top-level domains (gTLD) was implemented which represented a set of categories of names and multi-organizations.
    * gov, edu, com, mil, org, net, and int

* Internet Assigned Numbers Authority (IANA) maintains an annotated list of top-level domains in the DNS root zone database.

* For special purposes, such as network testing, documentation, and other applications, IANA also reserves a set of special-use domain names.
    * list contains domain names such as example, local, localhost, and test. 
    * Other top-level domain names containing trade marks are registered for corporate use. 
        * Example: brands such as BMW, Google, and Canon.

## Second-level and lower level domains (SLDs)

* Below the top-level domains in the domain name hierarchy are the second-level domain (SLD) names. 
    * These are the names directly to the left of .com, .net, and the other top-level domains. 
    * Example: in the domain example.co.uk, co is the second-level domain.

* Next are third-level domains, which are written immediately to the left of a second-level domain. There can be fourth- and fifth-level domains, and so on, with virtually no limitation. 
    * Example: an operational domain name with four levels of domain labels - sos.state.oh.us. Each label is separated by a full stop (dot). 'sos' is said to be a sub-domain of 'state.oh.us', and 'state' a sub-domain of 'oh.us', etc. 
    * In general, subdomains are domains subordinate to their parent domain. 
    * An example of very deep levels of subdomain ordering are the IPv6 reverse resolution DNS zones, e.g., 1.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.ip6.arpa, which is the reverse DNS resolution domain name for the IP address of a loopback interface, or the localhost name.    

## Helpful Diagram
<img src="http://use.bluehostspoke.com/wp-content/uploads/2014/07/first-through-fourth-level-domain.gif" />



## See also
* DNS
