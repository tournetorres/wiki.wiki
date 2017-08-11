[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## History

* you could only send messages to other users on the same system up until 1971.
* Ray Tomlinson sent the first email by addressing a user on another system using the ‘@’ symbol. 

## How it works

1. sender composes message using the email client on their computer.
2. When user sends the message, email text and attachments are uploaded to **SMTP (Simple Mail Transfer Protocol) server** as outgoing mail.
3. All outgoing messages wait in the outgoing mail queue while the **SMTP server communicates with the DNS (Domain Name Server)** to **find out where the recipient’s email server is located**. 
4. If the SMTP server finds the recipient’s email server, it will transfer the message and attachments. If the recipient’s server can’t be found, the sender will get a **“Mail Failure”** notification in their inbox.
5. The next time the recipient clicks “Send & Receive,” their **email client will download all new messages from their own email server**. 

* target domain’s mail exchange server is referred to as an **MTA, or Mail Transfer Agent** - it fetches the mail using a client that works via **POP** or **IMAP**.

## POP vs. IMAP

### POP

* POP stands for Post Office Protocol. 
    * like a post office, you can pop in, grab all of your mail, and then leave
        * don’t need to stay connected, and aside from leaving a copy on the server
        * You don’t need to stay connected, and aside from leaving a copy on the server, a pretty cut-and-dry procedure. 
        * If you don’t leave a copy on the server, it doesn’t require much space or bandwidth 
        * use POP to grab mail from several different inboxes on several different email servers and consolidate them on one.

        * **unidirectional** protocol - information travels one way. 
        * **client-oriented**
        * Once you download the email to a client, it’s up to the client to sort through its different statuses and so on. 
        * _That’s fine if you only ever access mail from one place. 
        It’d be tedious to sort through all of that info over several devices, assuming you’ve even kept a copy of each email on the server to begin with_

### IMAP

* Internet Message Access Protocol
    * more **server-oriented** and **bi-directional**. 
    * Clients have a two-way communication with their servers. 
    * All messages are kept on the server so multiple clients can access them. 
        * _When you check an email on your phone, it’s marked as read and during the next interaction with the server, that status is sent back so all other clients can be updated with it_ 

        * IMAP also supports an offline mode - changes are synched with the server the next time you’re online. 
        * Issues - storage and bandwidth

## Helpful Diagrams

<img src="https://www.interserver.net/tips/wp-content/uploads/2016/08/Email-Working.png" /><img src="https://i2.wp.com/www.visiondesign.com/wp-content/uploads/2010/02/illustration-how-email-works.jpg?ssl=1" />
## See also
* IMAP
* POP
* SMTP Server
* MTA