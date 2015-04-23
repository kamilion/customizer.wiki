#### Users should read this before creating a new issue.

> **Contents**
> 
> [Good examples](https://github.com/clearkimura/Customizer/wiki/Issue-submission#good-examples)
> 
> [For end users](https://github.com/clearkimura/Customizer/wiki/Issue-submission#for-end-users)
> 
> 1. [Check for open issues](https://github.com/clearkimura/Customizer/wiki/Issue-submission#1-check-for-open-issues)
> 2. [Create a new issue](https://github.com/clearkimura/Customizer/wiki/Issue-submission#2-create-a-new-issue)
> 3. [Explain the issue](https://github.com/clearkimura/Customizer/wiki/Issue-submission#3-explain-the-issue)
> 4. [Submit the issue and follow up](https://github.com/clearkimura/Customizer/wiki/Issue-submission#4-submit-the-issue-and-follow-up)
> 
> [For developers and contributors](https://github.com/clearkimura/Customizer/wiki/Issue-submission#for-developers-and-contributors)
> 
> 1. [Identify known issues](https://github.com/clearkimura/Customizer/wiki/Issue-submission#a-identify-known-issues)
> 2. [Documentation of known issues](https://github.com/clearkimura/Customizer/wiki/Issue-submission#b-documentation-of-known-issues)

***
#### Good examples

If the explained steps are troublesome to read, check out some good examples below.

* Simple problem descriptions in [issue #3](https://github.com/clearkimura/Customizer/issues/3), [issue 11](https://github.com/clearkimura/Customizer/issues/11) and [issue #33](https://github.com/clearkimura/Customizer/issues/33)

* Simple question raised in [issue #49](https://github.com/clearkimura/Customizer/issues/49) and [issue #77](https://github.com/clearkimura/Customizer/issues/77)

* Detailed problem descriptions with output log in [issue #64](https://github.com/clearkimura/Customizer/issues/64) or screenshot in [issue #74](https://github.com/clearkimura/Customizer/issues/74)

***
#### For end users

Before dealing with issues, are you making any [common mistakes](https://github.com/clearkimura/Customizer/wiki/Common-mistakes)? If you aren't and very sure of this, then proceed.

##### 1. Check for open issues

* The open issues are what you would see listed in the [Issues](https://github.com/clearkimura/Customizer/issues) page.

* Check if your currently facing issue is listed there. You can use "Filters" feature on GitHub [to search issues](https://help.github.com/articles/searching-issues) faster.

* If similar issues are nowhere found, then you should create a new issue.

   ![](https://github.com/clearkimura/CustomizerMedia/blob/master/PNG/issues-filter-new-labeled.png)

##### 2. Create a new issue

* On the same page, there is a **New issue** button around top-right area.

* Click on the button and you will be directed to the "New issue" page.

##### 3. Explain the issue

* Fill in the "Title" text field, which is usually short summary of your issue.

* Fill in the "Leave a comment" text area, which is the details of your issue including log output and steps to reproduce.

   * To see the output log, you *must* run Customizer from Terminal. Example output log when running Customizer GUI from Terminal is shown below.

   ![](https://github.com/clearkimura/CustomizerMedia/blob/master/PNG/customizer-gui-log-sample.png)

   * The output log from Terminal may be copied and pasted to somewhere like [GitHub Gists](https://gist.github.com/) or [Pastebin](http://pastebin.com/), then provide the link to the pasted log.

   * Screenshots could be helpful to describe the issue, if available.

##### 4. Submit the issue and follow up

* Click on **Submit new issue** button.

* Do follow up the issue you had submitted. The submitted issue may remain open or closed, depending on how much information is provided in step 3 above.

***
#### For developers and contributors

##### A. Identify known issues

* The known issues refer to issues that have been discovered by users, developers or contributors and have been verified by Customizer Development Team and/or someone on behalf.

* For any known issues, the following criteria applies:

  1. The issue still affects latest release of Customizer at that time

  2. The environment and/or factors that can reproduce the issue are well known

  3. Based on criterion ii., Customizer Development Team and/or someone is able to reproduce the issue

* When all three criteria above are satisfied, it can be filed as an official issue by applying the "Official" label to any existing issue that is open at the time of filing. Issues which are already closed because it became irrelevant can be ignored.

* These known issues can be easily found by [the label itself](https://github.com/clearkimura/Customizer/labels/Official).

##### B. Documentation of known issues

* In cases when the known issues would be included as part of documentation, the known issue may be numbered according to the standard format:

   ````
   ISSUE-YYYY-NNN (OPTIONAL TITLE)
   ````

  - YYYY is a four-digit year
  - NNN is a three-digit issue number registered for that year, with leading zeros
  - OPTIONAL TITLE is the short description for the issue, to be readable.

* For example, there are six issues identified in 2011, so the known issue will be numbered as ISSUE-2011-001, ISSUE-2011-002... ISSUE-2011-006.

* For each known issue, the following format may be applied:
 
  - **Issue name** (follow format as explained above)
  - **Summary** (short description of issue)
  - **Environment** (operating system, applications affected)
  - **Description** (long description of issue, including steps to reproduce the issue)
  - **Workaround** (temporal cure or clever tricks with limitations, but doesn't solve the issue; effective only at a time because issue can reoccur)
  - **Solution** (permanent cure that prevents or solves the issue)

* This section B. is part of standards which have been included in the official user guide since 2012. It is important to note that this section is used for documentation purpose (user guide or such) and *not* directly applicable to issues on GitHub `[*]`.

   `[*]` Some earlier issues on GitHub dated February 2014 are following section A. format. This is because these issues had been moved from the official user guide "as it is" at that time. Example is [issue #55](https://github.com/clearkimura/Customizer/issues/55) which was filed as **ISSUE-2011-005**.