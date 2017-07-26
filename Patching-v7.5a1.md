# 1. Maintenance
When a new release of Torbrowser becomes available, we pull the change to this repository's master branch, make a new branch out of the new release, apply our patch, commit the change to the new branch and tag the commit for later use.  
e.g. When a new release **tor-browser-52.2.0esr-7.5-1-build2** is available, we take the following steps to update this repository.
```bash
git checkout -b jondobrowser-52.2.0esr-7.5-1 tor-browser-52.2.0esr-7.5-1-build2
# apply patch (Please refer to Patching section)
...
git commit -m "patched some stuff"
# tag and sign the last commit
git tag -a "jondobrowser-52.2.0esr-7.5-1-build2" [last commit hash]
git config --local user.signingkey [gpgkey hash]
git tag -s "jondobrowser-52.2.0esr-7.5-1-build2" -m "patched some stuff"
# push to remote
git push origin jondobrowser-52.2.0esr-7.5-1
git push --tags
```

# 2. Patching  
## Change browser update URL and brand-related strings  
```bash
# Change update URL
sed -i -- 's#aus1.torproject.org/torbrowser/update_3#jondobrowser.jondos.de#g' ./browser/app/profile/firefox.js
sed -i -- 's#www.torproject.org/download/download-easy.html#jondobrowser.jondos.de/jondobrowser/#g' ./browser/branding/official/pref/firefox-branding.js
sed -i -- 's#www.torproject.org/projects/torbrowser.html#jondobrowser.jondos.de/jondobrowser/#g' ./browser/branding/official/pref/firefox-branding.js
while IFS='' read -r line || [[ -n "$line" ]]; do
	if [[ $line == *"app.update.url"* ]] && [[ $line == *"torproject.org"* ]]; then
		echo "pref(\"app.update.url\", \"https://jondobrowser.jondos.de/%CHANNEL%/%BUILD_TARGET%/%VERSION%/%LOCALE%\");"
	else
		echo "$line"	
	fi
done < "./browser/app/profile/firefox.js" > "./firefox.js_tmp"
mv ./firefox.js_tmp ./browser/app/profile/firefox.js

# Change proxy preferences
sed -i -- 's#pref("network.proxy.socks", "127.0.0.1");#pref("network.proxy.socks", "");#g' ./browser/app/profile/000-tor-browser.js
sed -i -- 's#pref("network.proxy.socks_port", 9150);#pref("network.proxy.socks_port", 0);#g' ./browser/app/profile/000-tor-browser.js
sed -i -- 's#pref("network.proxy.socks_remote_dns", true);#pref("network.proxy.socks_remote_dns", false);#g' ./browser/app/profile/000-tor-browser.js

# Modify brand
git grep -l 'TorBrowser' | xargs sed -i 's/TorBrowser/JonDoBrowser/g'
git grep -l 'Tor Browser' | xargs sed -i 's/Tor Browser/JonDoBrowser/g'
git grep -l 'Tor Project' | xargs sed -i 's/Tor Project/JonDos GmbH/g'
git grep -l 'Firefox and the Firefox logos are trademarks of the Mozilla Foundation.' | xargs sed -i 's/Firefox and the Firefox logos are trademarks of the Mozilla Foundation./JonDoBrowser and the JonDoBrowser logos are trademarks of JonDos GmbH, Germany./g'
```

## Make our addons can be recognized by browser at runtime without mozilla's blessing.  
```bash
# Disable update signature check
VerifySignatureFound=0
while IFS='' read -r line || [[ -n "$line" ]]; do
	if [[ $line == *"ArchiveReader::VerifySignature()"* ]]; then
		VerifySignatureFound=1
	fi
	echo "$line"
	if [ $VerifySignatureFound == 1 ] && [[ $line == *"}"* ]]; then
		VerifySignatureFound=0
		echo "return OK;"
	fi
done < "./toolkit/mozapps/update/updater/archivereader.cpp" > "./archivereader_tmp.cpp"
mv ./archivereader_tmp.cpp ./toolkit/mozapps/update/updater/archivereader.cpp

# Disable .xpi signature check for our addons
git grep -l 'addon.id == "torbutton@torproject.org" ||' | xargs sed -i 's/addon.id == "torbutton@torproject.org" ||/addon.id== "torbutton@torproject.org" || addon.id == "info@jondos.de" || addon.id == "jondo-launcher@jondos.de" || addon.id == "jondoswitcher@jondos.de" ||/g'
git grep -l 'addon.id != "torbutton@torproject.org" &&' | xargs sed -i 's/addon.id != "torbutton@torproject.org" &&/addon.id!= "torbutton@torproject.org" \&\& addon.id != "info@jondos.de" \&\& addon.id != "jondo-launcher@jondos.de" \&\& addon.id != "jondoswitcher@jondos.de" \&\&/g'
git grep -l 'aAddon.id == "torbutton@torproject.org" ||' | xargs sed -i 's/aAddon.id == "torbutton@torproject.org" ||/aAddon.id== "torbutton@torproject.org" || aAddon.id == "info@jondos.de" || aAddon.id == "jondo-launcher@jondos.de" || aAddon.id == "jondoswitcher@jondos.de" ||/g'

# Enable our addons along with tor addons
git grep -l 'torbutton%40torproject.org' | xargs sed -i 's/torbutton%40torproject.org/info%40jondos.de/g'
git grep -l 'tor-launcher%40torproject.org' | xargs sed -i 's/tor-launcher%40torproject.org/jondoswitcher%40jondos.de:0.1.1,jondo-launcher%40jondos.de/g'
```

## Before update is applied, JonDo must be turned off.  
```bash
TaskKillerAdded=0
while IFS='' read -r line || [[ -n "$line" ]]; do
	if [ $TaskKillerAdded == 0 ] && [[ $line == *"const int callbackIndex ="* ]]; then
		echo "#if defined(XP_WIN)"
		echo "  system(\"taskkill /F /T /IM JonDo.exe\");"
		echo "  system(\"wmic process where \\\"name like \'%java%\'\\\" delete\");"
		echo "#elif defined(XP_MACOSX)"
		echo "  system(\"pkill -f \'JAP.app\'\");"
		echo "#else"
		echo "  system(\"pkill -f \'java.*JAP.jar*\'\");"
		echo "#endif"
		TaskKillerAdded=1
	elif [[ $line == *"JonDo.exe"* ]]; then
		TaskKillerAdded=1
	fi
	echo "$line"
done < "./toolkit/mozapps/update/updater/updater.cpp" > "./updater.cpp.tmp"
mv ./updater.cpp.tmp ./toolkit/mozapps/update/updater/updater.cpp
```

## Change about:tbupdate page & details link  
After update is done, about:tbupdate page is opened to show the ChangeLog.txt.  
For updating ChangeLog.txt, please refer to [this wiki page](https://github.com/jondos/jondobrowser-build/wiki/How-to-update-changelog-in-about:tbupdate).  
Icon and redirect link in this page should be replaced.  
`./browser/base/content/abouttbupdate/AboutTBUpdateLogo.png` is a 128x128 image.  
Replace this with jondobrowser's logo.  
Next, redirect link (startup.homepage_override_url) is contained in `./browser/app/profile/000-tor-browser.js`.  
```javascript
pref("startup.homepage_override_url", "https://blog.torproject.org/category/tags/tor-browser");
```
Change this to your own blog page.  
