Cyta Api [Presented here](https://www.cyta.com.cy/mobile/misms/docs/WebSmsApiGuide_en.pdf) is a service that is given to all Cyta Subscribers.

There are some very amusing code samples [here](https://www.cyta.com.cy/mobile/misms/docs/WebSmsApiSampleCode.pdf) for all the exiting Windows specific Microsoft programming Languages.

But we use java.

In order to use it you have to register [here](https://www.cyta.com.cy/mycyta-register) and enabled it [here](https://www.cyta.com.cy/web-sms-api/en)

You will be given a secret key and along with your username these are the only information you need to send an sms. A full working example of the library is presented below:

    import com.object0r.toortools.helpers.CytaSmsHelper;
    
    public class CytaSmsReporterMain
    {
        public static void main(String args[])
        {
            try
            {
                String message = "This is a test message.";
                String recipient = "99123456";
                String username = "cytaUsername";
                String apiKey ="d597b151da333b8adfa666c6671f773a";
                if (CytaSmsHelper.sendSms(message,recipient, username, apiKey ))
                {
                    System.out.println("Message was successfully sent");
                }
                else
                {
                    System.out.println("There was some error sending the message.");
                }
    
            }
            catch (Exception e)
            {
                e.printStackTrace();
            }
        }
    }

Better error handling will follow, pull requests are welcome.

Created by Nikos Glikis