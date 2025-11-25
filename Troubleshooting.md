# 🔧 Troubleshooting

<div align="center">

**Solutions to common AppClust issues and problems**

[![Help Center](https://img.shields.io/badge/Help%20Center-Guides-green)](https://help.appclust.com)
[![Support](https://img.shields.io/badge/Support-Discussions-orange)](https://github.com/Erratums/ims-support/discussions)
[![FAQ](https://img.shields.io/badge/FAQ-Answers-blue)](FAQ)

</div>

---

## 📋 Table of Contents

- [Common Issues](#common-issues)
- [Login & Authentication](#login--authentication)
- [Account & Settings](#account--settings)
- [Data & Content](#data--content)
- [Performance Issues](#performance-issues)
- [Browser Issues](#browser-issues)
- [API & Integration](#api--integration)
- [Getting Additional Help](#getting-additional-help)

---

## Common Issues

### Issue: Cannot Sign In

**Symptoms:**
- Login page doesn't load
- Error message after entering credentials
- Redirected back to login page

**Solutions:**

1. **Check Cookies Settings**
   - Cookies must be enabled for AppClust to work
   - See: [Cookies are not enabled](https://help.appclust.com/article/cookies_are_not_enabled)

2. **Clear Browser Cache**
   - Clear browser cache and cookies
   - Try incognito/private browsing mode
   - Use a different browser

3. **Check Internet Connection**
   - Verify your internet connection
   - Check if other websites load
   - Try a different network

4. **Verify Account Status**
   - Check if your account is active
   - Contact support if account is suspended

> 📖 **Detailed Guide:** [Cookies are not enabled](https://help.appclust.com/article/cookies_are_not_enabled)

### Issue: Features Not Visible

**Symptoms:**
- Expected modules not showing on home screen
- Navigation items missing
- Features not accessible

**Solutions:**

1. **Check Module Visibility Settings**
   - Go to Settings → Visible Modules
   - Enable the modules you need
   - See: [Visible modules in Home Screen](https://help.appclust.com/article/visible_modules_in_home_screen)

2. **Check User Permissions**
   - Verify your user role has access
   - Contact administrator if needed

3. **Refresh the Page**
   - Hard refresh (Ctrl+F5 or Cmd+Shift+R)
   - Clear browser cache
   - Log out and log back in

> 📖 **Detailed Guide:** [Visible modules in Home Screen](https://help.appclust.com/article/visible_modules_in_home_screen)

---

## Login & Authentication

### Cookies Not Enabled

**Problem:** Cannot sign in with Google account or session not persisting.

**Solution Steps:**

1. **Enable Cookies in Browser:**
   - Click on 3rd party cookie blocking icon (top right of address bar)
   - Click "Site not working?" link
   - Click "Allow Cookies" button
   - Browser will refresh automatically

2. **Browser-Specific Instructions:**

   **Chrome:**
   - Settings → Privacy and security → Cookies and other site data
   - Allow all cookies or add exception for appclust.com

   **Safari:**
   - Preferences → Privacy
   - Uncheck "Block all cookies" or add exception

   **Firefox:**
   - Options → Privacy & Security
   - Set to "Standard" or add exception

> 📖 **Complete Guide:** [Cookies are not enabled](https://help.appclust.com/article/cookies_are_not_enabled)
> 💬 **Discussion:** [GitHub Discussion #6](https://github.com/Erratums/ims-support/discussions/6)

### Forgot Password

**Solution:**
1. Click "Forgot Password" on login page
2. Enter your email address
3. Check your email for reset link
4. Follow instructions to reset password

**If email not received:**
- Check spam/junk folder
- Verify email address is correct
- Wait a few minutes and try again
- Contact support if issue persists

### Account Locked

**Solution:**
- Wait 15-30 minutes and try again
- Contact support if account remains locked
- Verify you're using correct credentials

---

## Account & Settings

### Cannot Change Company Details

**Problem:** Unable to update company/organization information.

**Solution:**
1. Navigate to Settings → Organization
2. Click "Edit" or "Update" button
3. Make your changes
4. Save changes

**If still having issues:**
- Check if you have permission to edit
- Clear browser cache
- Try a different browser
- Contact support

> 📖 **Detailed Guide:** [Changing Company Details](https://help.appclust.com/article/changing_company_details)
> 💬 **Discussion:** [GitHub Discussion #14](https://github.com/Erratums/ims-support/discussions/14)

### Cannot Change Mobile Number

**Problem:** Unable to update phone/mobile number.

**Solution:**
1. Go to Settings → Account
2. Find "Mobile Number" or "Phone Number" section
3. Click "Edit" or "Change"
4. Enter new number
5. Verify with OTP if required
6. Save changes

> 📖 **Detailed Guide:** [Change Phone/Mobile Number](https://help.appclust.com/article/change_mobile_number)
> 💬 **Discussion:** [GitHub Discussion #15](https://github.com/Erratums/ims-support/discussions/15)

---

## Data & Content

### Cannot Find Items/Products

**Problem:** Items not appearing in list or search.

**Solutions:**

1. **Check Search Filters**
   - Clear all filters
   - Reset search query
   - See: [Advanced Search](https://help.appclust.com/article/advance_search)

2. **Check Table Display Settings**
   - Increase number of rows displayed
   - See: [How to show more rows in list/table](https://help.appclust.com/article/how_to_show_more_rows_in_list_table)

3. **Verify Item Status**
   - Check if items are archived or deleted
   - Verify category filters

> 📖 **Guides:**
> - [Advanced Search](https://help.appclust.com/article/advance_search)
> - [How to show more rows in list/table](https://help.appclust.com/article/how_to_show_more_rows_in_list_table)
> 💬 **Discussions:**
> - [Search Discussion #17](https://github.com/Erratums/ims-support/discussions/17)
> - [Table Rows Discussion #10](https://github.com/Erratums/ims-support/discussions/10)

### Product Codes Not Auto-Generating

**Problem:** Product codes are not automatically generated.

**Solution:**
1. Go to Settings → Items
2. Enable "Auto Generate" option
3. Set "Code Prefix" if needed
4. Set "Category Code Prefix" in category settings
5. Save settings

**Note:** Auto-generated codes use format: `Code Prefix + Category Code Prefix + Auto Generated Number`

> 📖 **Detailed Guide:** [Auto Generate Product Code](https://help.appclust.com/article/auto_generate_product_code)
> 💬 **Discussion:** [GitHub Discussion #3](https://github.com/Erratums/ims-support/discussions/3)

### Cannot Add Items to Invoice

**Problem:** Unable to add products/items to invoice.

**Solutions:**

1. **Check Item Availability**
   - Verify items exist in inventory
   - Check if items are active

2. **Use Pick Existing Item**
   - Click "Pick Existing Item" button
   - Search and select from list
   - See: [How to Add Items in Invoice](https://help.appclust.com/article/add_item_in_invoice)

3. **Check Permissions**
   - Verify you have permission to create/edit invoices
   - Contact administrator if needed

> 📖 **Detailed Guide:** [How to Add Items in Invoice](https://help.appclust.com/article/add_item_in_invoice)

### Cannot Find Quotations

**Problem:** Quotations section not visible or quotations missing.

**Solutions:**

1. **Check Module Visibility**
   - Go to Settings → Visible Modules
   - Enable Quotations module
   - See: [Visible modules in Home Screen](https://help.appclust.com/article/visible_modules_in_home_screen)

2. **Check Navigation Menu**
   - Look for Quotations in navigation
   - Use search to find quotations

3. **Check Filters**
   - Clear date and status filters
   - Check archived quotations

> 📖 **Detailed Guide:** [Where is My Quotations](https://help.appclust.com/article/where_is_my_quotations)

### Cannot Set Previous Invoice Date

**Problem:** Unable to set invoice date to a past date.

**Solution:**
1. Go to Settings → Invoices
2. Enable "Allow users to set previous date" option
3. Save settings
4. Now you can set previous dates when creating invoices

> 📖 **Detailed Guide:** [How to Set Previous Bill Date in Invoice](https://help.appclust.com/article/how_to_set_previous_bill_date_in_invoice)

### Cannot Update Invoice Date

**Problem:** Unable to change invoice date after creation.

**Solution:**
1. Open the invoice you want to update
2. Click "Update Date" or "Edit" button
3. Select new date
4. Save changes

> 📖 **Detailed Guide:** [Update Invoice Date](https://help.appclust.com/article/update_invoice_date)

---

## Performance Issues

### Slow Loading

**Problem:** Pages or data loading slowly.

**Solutions:**

1. **Check Internet Connection**
   - Test connection speed
   - Try a different network

2. **Clear Browser Cache**
   - Clear cache and cookies
   - Hard refresh (Ctrl+F5)

3. **Reduce Table Rows**
   - Show fewer rows per page
   - See: [How to show more rows in list/table](https://help.appclust.com/article/how_to_show_more_rows_in_list_table)

4. **Use Filters**
   - Apply filters to reduce data load
   - Use search instead of browsing all items

5. **Check Browser**
   - Update browser to latest version
   - Try a different browser
   - Disable browser extensions

### Timeout Errors

**Problem:** Requests timing out or errors occurring.

**Solutions:**
1. Check internet connection stability
2. Reduce amount of data requested
3. Use pagination for large datasets
4. Contact support if issue persists

---

## Browser Issues

### Browser Compatibility

**Supported Browsers:**
- Chrome (latest 2 versions) ✅ Recommended
- Firefox (latest 2 versions) ✅
- Safari (latest 2 versions) ✅
- Edge (latest 2 versions) ✅

**Unsupported:**
- Internet Explorer ❌
- Very old browser versions ❌

### Browser-Specific Issues

**Chrome:**
- Update to latest version
- Disable extensions that might interfere
- Clear cache and cookies

**Safari:**
- Enable cookies (see above)
- Check privacy settings
- Update to latest version

**Firefox:**
- Update to latest version
- Check privacy settings
- Disable strict tracking protection for appclust.com

---

## API & Integration

### API Authentication Errors

**Problem:** Getting 401 Unauthorized errors.

**Solutions:**
1. Verify API key is correct
2. Check API key hasn't expired
3. Ensure API key is included in Authorization header
4. Format: `Authorization: Bearer YOUR_API_KEY`

### API Rate Limiting

**Problem:** Getting 429 Too Many Requests errors.

**Solutions:**
1. Check your plan's rate limits
2. Implement exponential backoff
3. Reduce request frequency
4. Cache responses when possible
5. Consider upgrading plan

### Webhook Issues

**Problem:** Webhooks not being received.

**Solutions:**
1. Verify webhook URL is accessible
2. Check webhook endpoint is HTTPS
3. Verify webhook signature validation
4. Check webhook logs in dashboard
5. Test webhook endpoint manually

> 📖 **API Documentation:** [API Documentation](API-Documentation)

---

## Getting Additional Help

### Self-Service Resources

1. **Help Center:** [help.appclust.com](https://help.appclust.com)
   - Step-by-step guides
   - Video tutorials
   - Visual instructions

2. **Wiki Documentation:**
   - [Getting Started](Getting-Started)
   - [Features & Modules](Features-&-Modules)
   - [API Documentation](API-Documentation)
   - [FAQ](FAQ)

3. **GitHub Discussions:** [Community Support](https://github.com/Erratums/ims-support/discussions)
   - Search existing discussions
   - Ask questions
   - Share solutions

### Contact Support

**Email Support:**
- 📧 **Email:** info@appclust.com
- Include: Account details, issue description, steps to reproduce, screenshots

**Phone Support:**
- 📞 **Phone:** +971 55 768 6294
- Available during business hours

**GitHub Discussions:**
- 💬 [Create a Discussion](https://github.com/Erratums/ims-support/discussions)
- Search for similar issues first
- Provide detailed information

### Before Contacting Support

1. **Check Documentation:**
   - Review relevant guides
   - Check FAQ section
   - Search GitHub Discussions

2. **Gather Information:**
   - Error messages (screenshots)
   - Steps to reproduce
   - Browser and version
   - Account details (if safe to share)

3. **Try Basic Troubleshooting:**
   - Clear cache and cookies
   - Try different browser
   - Check internet connection
   - Restart browser/computer

---

## Quick Reference

### Common Solutions

| Issue | Quick Fix |
|-------|-----------|
| Can't sign in | [Enable cookies](https://help.appclust.com/article/cookies_are_not_enabled) |
| Modules not visible | [Check visibility settings](https://help.appclust.com/article/visible_modules_in_home_screen) |
| Can't find items | [Use advanced search](https://help.appclust.com/article/advance_search) |
| Too few rows shown | [Increase row count](https://help.appclust.com/article/how_to_show_more_rows_in_list_table) |
| Product codes not auto-generating | [Enable auto-generate](https://help.appclust.com/article/auto_generate_product_code) |
| Can't change company details | [Update organization](https://help.appclust.com/article/changing_company_details) |
| Can't change mobile number | [Update phone number](https://help.appclust.com/article/change_mobile_number) |

### Help Center Articles

- [Sign In or Create Account](https://help.appclust.com/article/sign_in_or_create_new_account)
- [Cookies Not Enabled](https://help.appclust.com/article/cookies_are_not_enabled)
- [How to Add Items](https://help.appclust.com/article/how_to_add_items)
- [Auto Generate Product Code](https://help.appclust.com/article/auto_generate_product_code)
- [Advanced Search](https://help.appclust.com/article/advance_search)
- [Add Items in Invoice](https://help.appclust.com/article/add_item_in_invoice)
- [Visible Modules](https://help.appclust.com/article/visible_modules_in_home_screen)
- [Show More Rows](https://help.appclust.com/article/how_to_show_more_rows_in_list_table)

---

<div align="center">

**Still Need Help?** [Contact Support](https://github.com/Erratums/ims-support/discussions) | [View FAQ](FAQ) | [Browse All Guides](https://help.appclust.com)

</div>

---

*Last Updated: January 2025*

