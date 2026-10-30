
# Introduction to Framework7 Progress Bar

Framework7 is an open-source HTML framework used to develop mobile and web applications with a native-like user interface. It provides various UI components that help developers create interactive and user-friendly applications.

A progress bar is a visual component that indicates the progress of a task or operation. In Framework7, progress bars are commonly used to display the status of file uploads, downloads, data processing, and other time-consuming operations.

Framework7 supports determinate and indeterminate progress bars. A determinate progress bar indicates how much of a task has been completed, whereas an indeterminate progress bar indicates that an operation is in progress without specifying its completion percentage.

**Types of [Framework7 Progress Bar](https://www.tpointtech.com/framework7-progress-bar)**

Framework7 provides different types of progress bars to communicate the status of operations.

**1. Determinate Progress Bar**

A determinate progress bar displays the completion percentage of a task. Developers can update its progress value as the operation advances.

For example, a progress bar displaying 60% indicates that 60% of the task has been completed.

Example:

<div class="progressbar" data-progress="60"></div>

In this example, the progress bar represents 60% completion.

**2. Indeterminate Progress Bar**

An indeterminate progress bar is used when the exact completion percentage or duration of a task is unknown.

Framework7 provides the progressbar-infinite class to create this type of progress bar.

Example:

<div class="progressbar-infinite"></div>

This example displays an animated progress indicator to show that an operation is running.

**3. Colored Progress Bar**

Framework7 allows developers to customize the appearance of progress bars using color-related CSS classes.

Example:

<div class="progressbar color-blue" data-progress="70"></div>
<div class="progressbar color-green" data-progress="50"></div>
<div class="progressbar color-red" data-progress="30"></div>

These examples demonstrate blue, green, and red progress bars with different completion percentages. Available color classes depend on the Framework7 version and theme.

**Framework7 Progress Bar JavaScript API**

Framework7 provides JavaScript methods to display, update, and hide progress bars. The following methods are available in the older Framework7 API used in this example.

**1. setProgressbar()**

The setProgressbar() method sets or updates the progress value of a determinate progress bar.

Syntax:

myApp.setProgressbar(container, progress, speed);

Parameters:

container: Specifies the progress bar's container or target element.

progress: Specifies the completion percentage.

speed: Specifies the animation duration in milliseconds.

The speed parameter is optional in versions that support the two-argument form.

Example:

myApp.setProgressbar('.progressbar', 75);

This example updates the targeted progress bar to 75%.

**2. showProgressbar()**

The showProgressbar() method displays a progress bar within a specified container.

Syntax:

myApp.showProgressbar(container, progress, color);

Parameters:

container: Specifies where the progress bar should appear.

progress: Specifies the initial progress percentage for a determinate progress bar.

color: Optionally specifies the progress bar's color in API versions that support this parameter.

Example:

myApp.showProgressbar('body', 40, 'blue');

This example displays a progress bar with an initial progress value of 40%.

**3. hideProgressbar()**

The hideProgressbar() method hides a progress bar that is currently displayed.

Syntax:

myApp.hideProgressbar(container);

Parameter:

container: Specifies the container associated with the progress bar.

Example:

myApp.hideProgressbar('body');

This example hides the progress bar associated with the specified container.

Note: These method signatures are based on the legacy Framework7 API. Newer Framework7 versions use different initialization patterns and progress bar APIs.

**Example of Framework7 Progress Bar**

The following example demonstrates a determinate progress bar with buttons that update its completion percentage.

HTML Program

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1">

    <title>Framework7 Progress Bar</title>

    <link rel="stylesheet"
          href="https://cdnjs.cloudflare.com/ajax/libs/framework7/1.4.2/css/framework7.ios.min.css">

    <link rel="stylesheet"
          href="https://cdnjs.cloudflare.com/ajax/libs/framework7/1.4.2/css/framework7.ios.colors.min.css">
</head>

<body>
    <div class="views">
        <div class="view view-main">
            <div class="pages">
                <div class="page">
                    <div class="navbar">
                        <div class="navbar-inner">
                            <div class="center">
                                Progress Bar Example
                            </div>
                        </div>
                    </div>

                    <div class="page-content">
                        <div class="content-block">
                            <p>Task Completion:</p>

                            <div class="progressbar"
                                 data-progress="25">
                            </div>

                            <p id="status">Progress: 25%</p>

                            <p>
                                <button onclick="updateProgress(25)">
                                    25%
                                </button>

                                <button onclick="updateProgress(50)">
                                    50%
                                </button>

                                <button onclick="updateProgress(75)">
                                    75%
                                </button>

                                <button onclick="updateProgress(100)">
                                    100%
                                </button>
                            </p>
                        </div>

                        <div class="content-block">
                            <p>Indeterminate Progress Bar:</p>

                            <div class="progressbar-infinite"></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/framework7/1.4.2/js/framework7.min.js"></script>

    <script>
        var myApp = new Framework7();
        var $$ = Dom7;

        function updateProgress(value) {
            myApp.setProgressbar(
                '.progressbar',
                value,
                300
            );

            document.getElementById('status').textContent =
                'Progress: ' + value + '%';
        }
    </script>
</body>
</html>

**Explanation of the Program**

Include Framework7 files: The program imports the Framework7 CSS and JavaScript files required to create the interface.

Create a progress bar: The progressbar class defines a determinate progress bar.

Set the initial value: The data-progress attribute specifies an initial progress value of 25%.

Add buttons: Four buttons allow users to select progress values of 25%, 50%, 75%, and 100%.

Update progress: The updateProgress() function calls myApp.setProgressbar() to change the completion percentage.

Display the percentage: The status paragraph displays the selected progress value.

Create an infinite progress bar: The progressbar-infinite class displays an animated indicator for an operation with an unknown completion time.

**Output**

When the program runs in a compatible browser, the page displays a determinate progress bar initially set to 25%, along with four buttons.

Clicking a button updates the progress bar and its accompanying percentage. A separate animated progress bar indicates an ongoing operation whose completion percentage is unknown.

Advantages of Framework7 Progress Bar

Framework7 progress bars offer several benefits for application development:

Visual feedback: They communicate the status of ongoing operations.

Improved user experience: They help users understand whether an operation is progressing.

Flexible customization: Developers can use different progress values and supported color classes.

Dynamic updates: JavaScript methods allow progress values to change during execution.

Multiple display options: Determinate and indeterminate progress bars serve different requirements.

**Applications of Framework7 Progress Bar**

Progress bars are useful in many web and mobile applications.

File uploads: Showing how much of a file has been uploaded.

File downloads: Indicating download completion.

Data processing: Displaying the progress of calculations or background tasks.

Form submissions: Informing users that a request is being processed.

Content loading: Displaying an animated indicator while content loads.

**Conclusion**

The Framework7 Progress Bar component helps developers display the status of ongoing operations in web and mobile applications. Determinate progress bars show measurable completion percentages, while indeterminate progress bars indicate activity when the completion time is unknown.

By using the appropriate CSS classes and JavaScript methods, developers can create progress indicators that improve usability and provide clear feedback during long-running operations.