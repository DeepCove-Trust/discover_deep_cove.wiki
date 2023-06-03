This sections covers making a new application file to update the app on the Google Play Store

**Note: the master branch should be used for deployment in order to create a release it is encouraged to merge changes from staging to master**

### Make sure that you have the 
- key.properties file
- the keystore file (DeepCove.jks)
- update the app level build gradle to sign in release mode

#### key.properties example
```
storePassword=<password>
keyPassword=<password>
keyAlias=key
storeFile=<location of the key store file, such as /Users/<user name>/key.jks>
```
#### app level build gradle changes
this:
```
  android {
```
to this:
```
  def keystoreProperties = new Properties()
   def keystorePropertiesFile = rootProject.file('key.properties')
   if (keystorePropertiesFile.exists()) {
       keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
   }

   android {
```
and this:
```
buildTypes {
       release {
           // TODO: Add your own signing config for the release build.
           // Signing with the debug keys for now,
           // so `flutter run --release` works.
           signingConfig signingConfigs.debug
       }
   }
```
to this:
```
signingConfigs {
       release {
           keyAlias keystoreProperties['keyAlias']
           keyPassword keystoreProperties['keyPassword']
           storeFile file(keystoreProperties['storeFile'])
           storePassword keystoreProperties['storePassword']
       }
   }
   buildTypes {
       release {
           signingConfig signingConfigs.release
       }
   }
```

Use the command `flutter build appbundle` to build the release bundle which is stored in the build folder if you have difficulties try running `flutter clean` to delete the build folder and then run `flutter build appbundle`

* note: Make sure that you update the version number in `pubspec.yaml` before doing the above step the version number which looks like this `1.0.0+1` 

Read up on this for advice on versioning https://semver.org/

An example of a change in version numbering is `1.0.0+1` to `1.0.1+2`

