---
index: true
course: "Independent study"
chapter: "Offensive security"
concept: "Phishing"
---

# Phishing

- email phishing
	- clone phishing - (imitation of legit services)
	- mode
		- email attachments
			- office document
			- pdf
			- 7zip/zip
			- shortcut files
			- calender invites
- smishing/vishing - sms/voice
	- voice cloning and deepfake
	- sim swapping
		- convince network provider to swap phone number from target sim card to sim card they control
	- caller id spoofing 
- phishing scale and targets
	- spear phishing
		- targeted and orchestrated against a group 
		- pretext is tailored to individuals
	- whaling
		- single target usually high profile 
		- same as above
		- long term campaign
- pretext
	- fabricated stories that gains a victim's trust 
	- social levers
		- urgency
		- fear
- malicious office macros
	- VBA - macros scripting language
	- mark of the web (Motw)
		- used to prevent downloaded files from external source
- prompt bombing
	- causes prompt fatigue
		- user gives in and accepts
	- BitM attack - fake browser in browser actually insanity wth is this
- malicious files
	- exe files (well known)
	- scr files - screen saver
	- hta files -window html application
	- jscript files
- mitigation
	- inbound email filters
		- based on:
			- reputation block list 
				- determined by
					- age of email domain
					- location
					- time 
					- frequency
- Web cloning
	- `wget -EkKpe robots=off -nd link
	- stump (cont tmr)
