## SETUP MailService

service add `private readonly mailerService: MailerService` to your constructor arguments
you should have

```javascript
constructor(private readonly mailerService: MailerService) {}
```

## SENDING the mail
### Basic mail format
```javascript
const sendMail = await this.mailerService
      .sendMail({
        to: 'example@usermanager.com',
        from: 'noreply@usermanager.com',
        subject: 'Testing Usermanager Mail services√',
        text: 'Hi, Hope we meet you well',
        html: '<h1>Hi, Hope we meet you well</h1>',
      });
```
### Using Templates
#### Current Variable:


```javascript
const sendMail = await this.mailerService
      .sendMail({
        to: 'example@usermanager.com',
        from: 'noreply@usermanager.com',
        subject: 'Testing Usermanager Mail services√',
        template: 'email', // The `.pug` or `.hbs` extension is appended automatically.
        context: {  // Data to be sent to template engine.
          hosturl: 'http://emmsdan.com',
          heading: 'john doe',
          body: 'Hi, I am a very short body',
          buttonurl: 'http://google.com/emmsdan',
          buttontext: 'Visit EmmsDan',
          footerurl: 'http://twitter.com',
          footertext: 'why did I put twitter'
        },
      });
```