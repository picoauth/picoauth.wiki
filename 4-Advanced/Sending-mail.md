If the password reset option is enabled, a way to handle outgoing mail should be configured. It is up to the user of the plugin what way is used is to send the mail.

## 1) Prepare the container.php for editing
Mailer configuration requires changes in the plugin's dependency container. See the section about [Customizing the dependency container](4-Advanced/the-dependency-container).

## 2) Providing Mailer implementation
PicoAuth uses a very simple interface `PicoAuth\Mail\MailerInterface` to send out mail. Any class implementing this interface can be set in the container definition - locate the Mail setup in your `container.php`. Example of setting the mail implementation:

```php
include 'Mailer.php';
$container->share('mailer','PicoAuth\Mail\Mailer');
```

The `Mailer.php` is a PHP class located in `config/PicoAuth/Mailer.php`. After the mailer is set, make sure that the `PasswordReset` class has it injected with `->withMethodCall('setMailer',['mailer'])` call.

# Mailer examples
The following examples of `Mailer.php` use PHPMailer, which can be installed using `composer require phpmailer/phpmailer`.

## Sendmail eample
```php
<?php
namespace PicoAuth\Mail;

class Mailer implements \PicoAuth\Mail\MailerInterface {

    protected $mail;

    public function setup() {
        $this->mail = new \PHPMailer\PHPMailer\PHPMailer;
        $this->mail->isSendmail();
        $this->mail->setFrom('noreplay@example.com', 'PicoAuth');
    }

    public function setTo($mail) {
        $this->mail->addAddress($mail);
    }

    public function setSubject($subject) {
        $this->mail->Subject = $subject;
    }

    public function setBody($body) {
        $this->mail->Body = $body;
    }

    public function send() {
        return $this->mail->send();
    }

    public function getError() {
        return $this->mail->ErrorInfo;
    }
}
```

## SMTP example
Only the setup method would differ from the previous example:

```php
    public function setup() {
        $this->mail = new \PHPMailer\PHPMailer\PHPMailer;

        $this->mail->isSMTP();
        $this->mail->Host = 'smtp.example.com';    // Specify SMTP server
        $this->mail->SMTPAuth = true;              // Enable SMTP authentication
        $this->mail->Username = '...';             // SMTP username
        $this->mail->Password = '...';             // SMTP password
        $this->mail->SMTPSecure = 'ssl';           // Enable encryption
        $this->mail->Port = 465;                   // SMTP port
        $this->mail->From = 'noreply@example.com'; // The address sending the email 
        $this->mail->FromName = 'PicoAuth';        // The name field
    }
```

## Other options
Refer to the documentation of the mailing library/platform for other examples of sending mail.
