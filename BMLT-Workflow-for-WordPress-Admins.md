
# Installation

You must have a functioning WordPress installation to install this plugin. To use the plugin effectively, you require a functioning BMLT Root Server, with BMLT version number >= 3.0.0 , and a login on the BMLT Root Server that will be used to make meeting changes on behalf of trusted servants.



# BMLT Root Server Configuration

The plugin works by making changes to BMLT on behalf of WordPress users (Trusted Servants). To facilitate this, it requires you to create a BMLT Root Server user that will be used to make changes to BMLT meetings.

This BMLT Root Server user needs to be a Service Body Administrator, and enabled to edit for any of the service bodies you wish to use within the BMLT Workflow plugin. Pick a random password for this user and save it somewhere, as you'll need it to configure BMLT integration in the plugin.

![image](https://user-images.githubusercontent.com/99465040/219855694-3bc7b8f0-8e73-4b3d-8dec-a096d2fc3746.png)

![image](https://user-images.githubusercontent.com/99465040/219855703-b3a48563-1ba2-4fdf-ba54-314c53fce127.png)



# WordPress Configuration

Install the plugin by using Add New from your plugins menu:

![image](https://user-images.githubusercontent.com/99465040/218081901-d7fc9496-0a89-4210-884f-9abdbbcc9821.png)

Search for `bmlt-workflow` and if it looks similar to below, install.

![image](https://user-images.githubusercontent.com/99465040/218082080-52d25634-a49e-4f50-a336-efb913c7948e.png)



# Plugin Configuration

## Configure BMLT Integration

First step is to configure the BMLT Integration settings. Find the BMLT Workflow menu in your WordPress administration bar and select 'Configuration'

![image](https://user-images.githubusercontent.com/99465040/218082547-d8b8626b-5467-431a-ade0-6b392736b725.png)

Select 'Update BMLT Root Server Configuration'

![image](https://user-images.githubusercontent.com/99465040/219855090-63f2b09e-bb3e-4d20-bb06-0eae9dc0267b.png)

Input your BMLT server address, plus the username and password for a user configured inside BMLT.

You need to test these settings before you are allowed to save. If you've configured this correctly, you will see some ticks showing that your BMLT Root Server is available and can be logged into with these details.

![image](https://user-images.githubusercontent.com/99465040/218084085-aac0e7aa-f7b6-4944-a00a-3806c8079b5b.png)



## Service Body Configuration

The Service Body configuration tab is where you can choose the BMLT Service Bodies that appear on the end user meeting change form.
By ticking the 'display on end-user form' box, meetings associated with this service body will be searchable and changes/new meetings can be submitted.
By adding users to the 'WordPress users with access' box, WordPress users (trusted servants) that you create can be given access to the submissions management page for this service body. If you add the same trusted servant to multiple service bodies, the submissions management page for this trusted servant will show the aggregate of all submissions for all authorised service bodies. For more information about configuring WordPress users, see [[WordPress User Configuration]](https://github.com/bmlt-enabled/bmlt-workflow/wiki/HOWTO:-BMLT-Workflow-for-WordPress-Admins#wordpress-user-configuration) below.

**Don't forget to press 'Save' to ensure your service body changes are saved to the plugin.**

In the image below, trusted servants with WordPress accounts 'admin' and '2' are provided access to manage Mid-Hudson Area Service, and this service body is also shown on the end-user form.

![image](https://user-images.githubusercontent.com/99465040/219855997-dc91c023-2f98-4cd0-8843-a820c2450cbb.png)



## Wordpress Form Configuration

Create a new page on your WordPress site to host the meeting change form.

Inside this page, you need to include the text `[bmltwf-meeting-update-form]`. Wherever this text is located, the form will be displayed when an end-user lands on this page.

![image](https://user-images.githubusercontent.com/99465040/219856305-ae568e58-566d-46d1-857c-a1483971365a.png)

![image](https://user-images.githubusercontent.com/99465040/219856338-62609e21-d3ab-45c8-8f2f-a6039d2dee2a.png)

If everything is going well, by selecting 'view' on your page from the WordPress pages tab, you should see a working BMLT Meeting Change form and be able to search for meetings and perform meeting change requests.

![image](https://user-images.githubusercontent.com/99465040/219856427-6c124a84-02af-45b4-ac07-c79cf1965275.png)

To use the correspondence feature, you can add another page containing the shortcode `[bmltwf-correspondence-form]` and configure the BMLT Workflow plugin to use that via the Correspondence Page option.

# Plugin Configuration Options

This section describes all the options currently available on the plugin configuration page.

* Email From Address 
    * When the plugin sends notifications to a submitter, or notifies the trusted servants that they have a new submission to approve, this will be the email address used in the From: line

* Default for close meeting submission
    * Close meeting submissions can either unpublish or delete the meeting entirely. This setting chooses the default for trusted servants, but they can always override this at the time they approve a close meeting submission.

* Trusted servants can delete submissions
    * This setting determines whether the Delete button will be enabled for trusted servants within the submission page. Deleting a submission removes it entirely from the list, but does not affect the meeting it refers to.

* Google Maps API Key
    * BMLT Workflow requires Google Maps connectivity to display the map view in the quickedit window (Maps Javascript API) and to geolocate meetings before sending to BMLT (Geolocation API). BMLT Workflow can either use a Google Maps API retrieved from the BMLT Root Server, or you can provide a custom API key just for BMLT Workflow. If you have issues with Google Maps, such as having referer restrictions on your BMLT Root Server API key, you can use a custom API key here instead. See https://github.com/bmlt-enabled/bmlt-workflow/wiki/BMLT-Workflow-for-WordPress-Admins#google-maps-api-key for more details.

* Remove Virtual Meeting details when venue is changed to 'face to face'
    * If a user submits a meeting change and may adjust the venue type from Virtual Only to Face-to-Face. This setting determines whether we clear the virtual meeting settings entirely during this type of change, or if we leave them in BMLT.

* Optional form fields
    * Depending on your use of BMLT, you may want to enable or disable some form fields, make them required, or rename them entirely. For example, some countries may use the term 'Zip Code' and others may use 'Post Code'. This section allows you to change the display of these fields and the associated behaviour of the submission form.

* Field Service Office configuration
    * The Australian Region emails the local field service office on new meeting creation, to allow them to send out new meeting packs. This feature is optional, so this setting allows you to disable this functionality, or change the email address for your local FSO.

* Email Template for New Meeting
    * This is the email template sent to the form users when they successfully submit a meeting change. 

* Correspondence Form
    * Use this field to enable the correspondence feature, by publishing a wordpress page containing the '[bmltwf-correspondence-form]' shortcode and selecting it here. Once you have chosen a page, the feature will be enabled in the submissions management page.
## Email Template Field Substitution

You can add fields to email templates to substitute content from form submissions and meeting data. The system now provides a comprehensive set of fields available across all email types.

### Common Fields (Available in All Email Templates)

These fields are automatically available in all email templates:

**Site Information:**
- `{field:site_name}` - WordPress site name
- `{field:admin_url}` - Link to BMLT Workflow admin submissions page

**Submission Information:**
- `{field:change_id}` - Submission ID number
- `{field:submitter_name}` - Full name of person who submitted the form
- `{field:submitter_email}` - Email address of submitter
- `{field:submission_type}` - Type of submission (New Meeting, Modify Meeting, Close Meeting)
- `{field:service_body_name}` - Name of the service body
- `{field:submission_time}` - When the submission was made
- `{field:name}` - Meeting name from submission

**Meeting Data Fields (When Available):**
When a meeting ID is associated with the submission, all BMLT meeting data becomes available:

- `{field:meeting_name}` - Meeting name from BMLT
- `{field:meeting_day}` - Meeting day (1=Sunday, 2=Monday, etc.)
- `{field:meeting_start_time}` - Meeting start time
- `{field:meeting_location_text}` - Meeting location name
- `{field:meeting_location_street}` - Street address
- `{field:meeting_location_municipality}` - City/town
- `{field:meeting_location_province}` - State/province
- `{field:meeting_location_postal_code_1}` - Postal/ZIP code
- `{field:meeting_location_nation}` - Country
- `{field:meeting_formatIds}` - Meeting format IDs
- `{field:meeting_published}` - Publication status
- `{field:meeting_serviceBodyId}` - Service body ID
- And all other BMLT meeting fields with `meeting_` prefix

### Email-Specific Fields

**Admin Notification Emails:**
- `{field:submission}` - Formatted table of submission details

**Submitter Acknowledgement Emails:**
- `{field:submission}` - Formatted table of submission details

**Approval Emails:**
- `{field:action_message}` - Message from trusted servant (if provided)

**FSO (Starter Kit) Emails:**
- `{field:contact_number}` - Contact phone number
- `{field:starter_kit_postal_address}` - Mailing address for starter kit

**Correspondence Emails:**
- `{field:correspondence_url}` - Link for submitter to view/reply to correspondence
- `{field:last_correspondence}` - Content of the most recent message

### Subject Line Support

All email templates now support field substitution in both subject lines and email bodies. Custom subject lines can be configured for each email type and will use the same field substitution system.

### Conditional Content
Fields that don't exist or are empty will be replaced with empty strings, so templates remain functional even when optional data isn't available.

### Usage Examples

**Subject Line with Meeting Data:**

```
Subject: Update for {field:meeting_name} - ID #{field:change_id}
```
**Email Body with Meeting Information:**
```html
Dear {field:submitter_name},

Your request for {field:meeting_name} has been processed.

Meeting Details:
- Day: {field:meeting_day}
- Time: {field:meeting_start_time}
- Location: {field:meeting_location_text}
- Address: {field:meeting_location_street}, {field:meeting_location_municipality}

Submission ID: {field:change_id}
Service Body: {field:service_body_name}
```

# WordPress User Configuration

You can assign any WordPress user permission to manage submissions for a service body. As you will likely not want to give any more access to WordPress to most plugin users, you can assign them the 'BMLT Workflow Trusted Servant' role when creating them within WordPress.
This role only has permission to view the submission page, and will be filtered by the service bodies that your user is assigned to.

![image](https://user-images.githubusercontent.com/99465040/219906700-6df1c1f1-c573-4f54-9acf-f2a95883ec6b.png)

# Google Maps API Key

The following settings should be configured for your custom Google Maps API key. Ensure you have created the restrictions on APIs to Maps Javascript API and Geolocation API.

**Do not use an unrestricted key for this plugin.**

![image](https://user-images.githubusercontent.com/99465040/222647252-57eae5dd-56cf-46a1-a40c-a38af6354c7b.png)

# Correspondence

1.1.28 of the plugin introduces the correspondence feature. Correspondence allows a Trusted Servant to send a message to a submitter, who will receive an email telling them that correspondence is available. The submitter will receive a link back to a correspondence view page where they can respond to the Trusted Servant. 

Correspondence is available until the meeting submission has been approved/rejected/deleted or for 3 months after the last correspondence. After this period the correspondence public page will no longer show the thread. Correspondence can also only be initiated by a Trusted Servant, however after you've initiated correspondence the submitter can continue to add more correspondence to the thread.

To enable the correspondence feature, publish a page containing the shortcode `[bmltwf-correspondence-form]` and configure the BMLT Workflow plugin to use that via the Correspondence Page option.
