<!-- [<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## What is it?

* 'S' stands for **secure**
* used to transmit sensitive and private information 
* put simply: adds keys to the system, and you have to have the appropriate key to unlock the securities to get to the data.
    * your standard HTTP protocol with a generous layer SSL/TLS encryption

* HTTPS communications certify themselves so that you know that they are in play. 
* You can tell they're working properly when the URL turns green, and there's a little lock symbol at the beginning of it. 

## How does it work?

* layers a **SSL/TLS encryption layer** on top of it
    * Servers and clients still speak exactly the same HTTP to each other
    * BUT over a **secure SSL connection** that **encrypts and decrypts their requests and responses**. 
    
    * The SSL layer:
        * Verifies that you are talking directly to the server that you think you are talking to
        * Ensures that only the server can read what you send it and only you can read what it sends back
        
     * Establishing SSL connection:
        * satisfy the client that it is talking to the right server
        * parties agree on a **“cipher suite”**, which includes which encryption algorithm they will use to exchange data
        * parties agree on any necessary keys for this algorithm 

     * SSL Handshake
        1. Hello
        2. Cerfificate Exchange
        3. Key Exchange 

## Tips/Gotcha

* anyone can intercept every single one of the messages you exchange with a server, including the ones where you are agreeing on the key and encryption strategy to use, and still not be able to read any of the actual data you send.

## Helpful Diagram
<img src="https://image.slidesharecdn.com/https-and-ssl-certificates-website-security-just-got-a-lot-more-important-141110113952-conversion-gate01/95/https-everywhere-and-ssl-certificates-website-security-just-got-a-lot-more-important-5-638.jpg" />



## See also
* IP (Internet Protocol)
* TCP/IP
* HTTP
* SSL 
* Certificate
* Secure
* Key -->
