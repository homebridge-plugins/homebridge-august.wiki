Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check your August/Yale credentials, and remember the first login needs the emailed/texted verification code entering into the settings. The log says *"A verification code has been requested and should arrive by email or text shortly"* when it is waiting for one
- Pick the right **Account Brand** in the settings
- **Yale Home** accounts (common outside North America) can no longer sign in through this plugin - Yale has switched off password login. Check whether your lock supports native HomeKit instead
- If you see 403 errors, check the **Country Code** in the settings
- The log usually contains the exact reason. For more detail, set this plugin's **Plugin Logging Level** to **Debug**, or turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- Check the device works in its own manufacturer app first - the plugin can only see what the account sees
- If your lock already works with HomeKit by itself, the plugin skips it. Turn on **Override HomeKit Enabled** for that lock to add it anyway

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-august/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-august/issues/new/choose) and include your Homebridge log
