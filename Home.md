Welcome to the CPQ wiki!

If using an Android phone with a low-res camera, the HPE Haven OnDemand OCR API does not properly recognize text. Unfortunately, that prevents us from parsing accurate date and time information to auto-populate the fields of a new calendar event.
In order for us to run a successful OCR, we had to: take a high-quality photo, save it onto the phone, and hardcode the saved photo's filepath.
If camera quality was not an issue, we would have run the code on line 159 (below "Real Path") in our CamActivity.java file. Instead, we used the code on line 161 (below "Hardcoded/saved path").

The event poster we ran our code against is: 
![]([CPQ_event](http://i.imgur.com/lHBE7XD.jpg))
http://imgur.com/lHBE7XD

The parsed OCR response is: 
http://imgur.com/oSsuf5T