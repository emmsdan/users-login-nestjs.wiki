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
  console.log(sendMail);
```
### Using Templates
You can add your own ***.hbs*** templates in `'dist/static/templates/'`

#### Current Variable:


```javascript
const sendMail = await this.mailerService
      .sendMail({
        to: 'example@usermanager.com',
        from: 'noreply@usermanager.com',
        subject: 'Testing Usermanager Mail services√',
        template: 'email', // The `.pug` or `.hbs` extension is appended automatically.

        context: {  // Data to be sent to template engine.
          hostURL: 'http://usermanager.io',  //your hosturl to be used on the logo
          logoURL: '', // logo url
          heading: 'Registration Success', // header. text only
          body: 'Hi, I am a very short body', // the main body of the message. can include html tags
          useButton: true, // if button is to be displayed default false
          buttonURL: 'http://google.com/emmsdan',
          buttonText: 'Confirm Account',
          footerURL: 'http://unsubscribe.com',
          footerText: 'unsubscribe'
        },
      });
 console.log(sendMail);
```
