If you are looking at adding a new sample to the oneAPI ecosystem, we welcome your input! To do so, please perform the following steps.

1. Inform the samples maintainers (Program Manager) of your proposed sample, and we will work with you on the requirements
2. [Add an Issue](https://github.com/oneapi-src/oneAPI-samples/blob/master/.github/ISSUE_TEMPLATE/new_sample.md) to the oneAPI-samples repo with the title `Request to add a oneAPI Sample <YourSampleName>`.
    * Enter a description of your proposed sample and anything else required by this template
        * Within the description, include the purpose of the Code Sample, ie what is this sample showing that others in this family of code samples does not
    * Request the following GitHub users in the body of your proposal
        * Add a @[Domain Expert](https://github.com/oneapi-src/oneAPI-samples/wiki/Reviewers-and-Domain-Experts)
    * Get approval from the oneAPI Samples working group, please fill out this [form](https://teams.microsoft.com/l/file/576476E2-256A-4AF9-A1A9-9619A3DB9EB2?tenantId=46c98d88-e344-4ed4-8496-4ed7712e255d&fileType=pptx&objectUrl=https%3A%2F%2Fintel.sharepoint.com%2Fsites%2FOneAPICodeSamplesCommittee%2FShared%20Documents%2FGeneral%2FNewSample_Approval_Template_v0.7.pptx&baseUrl=https%3A%2F%2Fintel.sharepoint.com%2Fsites%2FOneAPICodeSamplesCommittee&serviceName=teams&threadId=19:d29358239f3343f2b26f0c13a47a478d@thread.skype&groupId=1bc67a43-c3a0-4246-98e2-21f851672b78)
        * Note: These third-party components, require additional approvals via the Intel Open Source Product Development Team(OSPDT). This can take 1-4 weeks depending on the scheduling and complexity of the request 

3. Fork the [oneAPI_samples repo](https://github.com/oneapi-src/oneAPI-samples)

> Note: See step 1. on the ['Making a contribution to the repository' wiki page](https://github.com/oneapi-src/oneAPI-samples/wiki/Github-Steps-for-Contribution#making-a-contribution-to-the-repository) for help with creating a fork.

4. Clone your new _fork_ of the oneAPI-samples repo to your local system. It helps if you rename the clone of your forked repo on your local disk, for example, like this:
```
git clone https://github.com/<YourGitHubName>/oneAPI-samples.git oneAPI-samples-fork
```

> IMPORTANT: Do not clone the oneAPI-samples repository: https://github.com/oneapi-src/oneAPI-samples. You need to clone YOUR fork of the oneAPI-samples repo. You can only push directly into your cloned repo. Attempting to push into the oneAPI-samples will fail.

5. Create a new Branch within your cloned repo to hold your sample. Try to be accurate with your folder placement within your working clone. If you aren't sure, we can adjust it to the correct location later.

6. Write your proposed sample using proper coding guidelines, see the Guidelines section within the [Wiki](https://github.com/oneapi-src/oneAPI-samples/wiki/General-Guidelines). Here are a few of them:
    * Any new dependencies, libraries, binaries, images, etc. communicate the addition asap to the [Domain Expert](https://github.com/oneapi-src/oneAPI-samples/wiki/Reviewers-and-Domain-Experts)
    * Use consistent variable and type naming​ ​[Google Coding Style Guidelines](https://google.github.io/styleguide/cppguide.html)
    * Use consistent source code formatting​​ [Google Coding Style Guidelines](https://google.github.io/styleguide/cppguide.html)
         * Enforced via "clang-format" config file  `clang-format -style=google -i file.cpp`
         * Do not use std::endl except in an exception
         * If you have any questions, seek a review from the people identified in step 1
             * Add user to YOUR FORK from Step 1
             * Create an Issue in YOUR FORK and assign it to the above user  
    * Need to add a samples.json file, use the one from the [Mandlebrot sample](https://github.com/oneapi-src/oneAPI-samples/blob/master/DirectProgramming/DPC%2B%2B/CombinationalLogic/mandelbrot/sample.json) for additional information on the sample.json see the [wiki pages](https://github.com/oneapi-src/oneAPI-samples/wiki)
       
    * Create a README.md for your sample, using the [mandelbrot `README.md`](https://github.com/oneapi-src/oneAPI-samples/tree/master/DirectProgramming/DPC%2B%2B/CombinationalLogic/mandelbrot/README.md) as an example
        * Any questions, please contact the readme [Domain Expert](https://github.com/oneapi-src/oneAPI-samples/wiki/Reviewers-and-Domain-Experts)
    * Validate your sample using Intel's DevCloud.

7. Set your sample up for submission to the repo
    * Have concept approval from oneApi samples Team (see step 1. above)
    * Perform the preliminary SDL requirements
        * PHP samples - Perform bandit scans, fix issues and submit a report to the Program Manager
        * C++ Samples
            * Compile your code using compiler flag "enable -Wall -Wformat-security -Werror=format-security" this will provide a report of any errors that may have been missed.
    * Set up for CI
        * Create a `sample.json` file in the root of your sample folder `oneAPI-samples-fork/<MySampleFolderName>`
            Use the [mandelbrot `sample.json`](https://github.com/oneapi-src/oneAPI-samples/blob/master/DirectProgramming/DPC%2B%2B/CombinationalLogic/mandelbrot/README.md) as a template
        * Modify the `sample.json` file variables as necessary for _**your**_ sample
            * To create a GUID for your `sample.json` file
                * Go to [GUID Generator](https://www.guidgenerator.com)
                * Check the 'Uppercase' and 'hyphens' boxes
                * Push the "Generate GUIDs" button
                * Copy the GUID from the box e.g.: 825BEB2D-C9FA-4527-8770-9F7D765AAAAA
            * For assistance determining the correct "Categories" field in your `sample.json` file, you can see the current list by doing the following
                * Download and install an oneAPI toolkit [oneAPI Toolkits](https://software.intel.com/content/www/us/en/develop/tools/oneapi.html)
                * run the setvars script (located in the oneAPI root installation folder)
                * type `oneapi-cli --ignore-os` at the prompt
                * select the C++ option and review the samples that are presented
            * Go here for assistance with the [`ciTest` object](https://github.com/oneapi-src/oneAPI-samples/wiki/sample-json-ci-test-object)
        * Modify the guids.json file
            * File is located at [.repo-tools/Docs_Automation/guids.json](https://github.com/oneapi-src/oneAPI-samples/tree/master/.repo-tools/Docs_Automation/guids.json)
            * Need to add to the bottom of this file GUID, NAME and Version - see earlier entries for a examples
* To validate that your `sample.json` is free of [syntax errors](https://jsonlint.com/)
    * License Files
        * License.txt (Requirement)- By default, all sample code should use the MIT license and the License.txt file from the root of this repo should be included in the root of the sample
        * third-party-programs.txt (TPP file) (Required/optional)- if the sample is using any third-party components, the sample will require prior approval thru OSPDT and must be compatible with the MIT License. Once approval has been completed a new "third-party-programs.txt" will be added to the root of this repo, which the sample author will then include in the root of the sample being developed. 
            * Required - Including the TPP file is a requirement for any sample with third party components
            * Optional - if not using third-party, it can still be included but is not required

8. Pushing your new sample and/or changes into your oneAPI-samples _fork_ repo
    *  Do a git status to make sure the only changes are for your sample; be sure that you do not accidentally make changes outside of your sample.
    *  Add and Commit to your fork's custom branch within your fork clone).

        > Make sure you always use the `git commit -s` option when making your commits. Your commits must be signed.

        ```
        git add .
        git commit -s
        git push origin
        ```

    * If you get an authentication error at this point, there could be a couple of problems:
        * Your GitHub configuration is bad.
        * You are using the wrong password.
        * You cloned the main repo instead of a fork of it.

9. Create a Merge Request to merge this sample from your fork and Branch to the [oneAPI-samples](https://github.com/oneapi-src/oneAPI-samples/) repo
    * See the GitHub docs regarding how to make a [Pull Request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork), especially steps 3, 4, and 5.
    * Since you are making a pull request from a forked repo, be sure that:
        * You click the "compare across forks" link
        * Set the "base repository" (left side) so it points to the oneAPI-samples repo
        * Set the "head repository" (right side) so it points to your Branch within your forked repo
    * When creating the merge request, the description box is auto-populated with a checklist.
        * If all these steps are not done, please add WIP to the beginning of the title and finish your Merge Request.
        * When all the checklist is done, please update the description and remove the WIP from the title.

10.  Review the Merge Request for various issues, The oneAPI Team will be reviewing your code and may or may not request changes. Once the sample has one review, the ci will run and you will be required to fix any additional issues found

11. When the sample gets tagged for a production  build, verify your sample shows up in the IDE correctly by downloading the new toolkit
Testing in IDEs 
    * If the sample is supported in IDEs, it will automatically appear in Visual Studio and Eclipse sample browsers after merge. Sample owners should verify their sample in supported IDEs by installing the respective toolkit. 
        * Eclipse instructions: https://software.intel.com/content/www/us/en/develop/documentation/get-started-with-intel-oneapi-base-linux/top/run-a-sample-project-using-an-ide.html 
        * Visual Studio instructions: https://software.intel.com/content/www/us/en/develop/documentation/get-started-with-intel-oneapi-hpc-windows/top/run-a-sample-project-with-visual-studio.html 


