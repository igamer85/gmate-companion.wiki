# how gMate Companion works

## why this app exists
bedrock edition doesnt have java fabric mods, so mobile players usually have to juggle external apps for voice chat. gMate Companion runs lightly in the background and connects to your gMate session so you can control things smoothly while staying inside minecraft.

## how login data is stored
the app uses `SecureVault.kt` built on top of android `EncryptedSharedPreferences` and `MasterKey` (AES256_GCM / AES256_SIV). your session token and username stay encrypted on your phone instead of plain shared preferences. when you log out, `clear()` wipes the stored session cleanly.
