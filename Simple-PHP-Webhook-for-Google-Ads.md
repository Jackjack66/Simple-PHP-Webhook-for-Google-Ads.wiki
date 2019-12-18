The PHP code below connects your Google Ads lead form extensions and sends notifications instantly.
How to Create a Webhook for Lead Form Extensions in Google Ads
<?php
$Google_data = file_get_contents(“php://input”);
$decoded_data= json_decode($Google_data, true);
$pass=”Key Used in Form Extensions“;
if ( $pass == $decoded_data[“google_key”]){
$lead_id = $decoded_data[“lead_id”];
$campaign_id = $decoded_data[“campaign_id”];
$bodyemail .= “Name: ” . $decoded_data[“user_column_data”][0][“string_value”];
$bodyemail .= “<br>Phone: ” . $decoded_data[“user_column_data”][1][“string_value”];
$bodyemail .= “<br>Email: ” . $decoded_data[“user_column_data”][2][“string_value”];
}
$bodyemail .= “<br>Campagin ID: “. $campaign_id;
$bodyemail .= “<br>lead ID: “. $lead_id;
//Change with your emails
$emailfrom = “your WordPress Email Address as sender“;
$emailto = “Your Email Address“;
$subject = “Google Ads | Lead form extension”;
$headers = “From: ” . $emailfrom . “\r\n”;
$headers .= “Reply-To: “. $emailfrom . “\r\n”; //Optional
$headers .= “MIME-Version: 1.0\r\n”;
$headers .= “Content-Type: text/html; charset=utf-8\r\n”;
@mail($emailto, $subject, $bodyemail, $headers);
}
?>
How to Test and Troubleshoot the Lead Form Extension Webhook
If you have uploaded the webhook to your server and created a Lead Form Extension, click on “SEND TEST DATA” below the “Manage your leads with a webhook (optional)” section. Shortly after, you should receive a test email from Google Ads if the webhook was set up correctly. p If you do not receive an email, check your junk and spam folders.
More details about [Webhook for Google’s Lead Form Extension](https://zigma.ca/blog/webhook-googles-lead-form-extension/)