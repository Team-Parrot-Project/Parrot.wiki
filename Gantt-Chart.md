A Gantt chart is a visual tool that displays project tasks as horizontal bars on a timeline, enabling efficient project planning, tracking, resource allocation, bottleneck identification, and progress monitoring in project management apps.

We Implemented an intuitive user experience for the Gantt chart visualization in Parrot by leveraging the capabilities of npm packages such as [moment](https://momentjs.com/) for time manipulation, [snapsvg](http://snapsvg.io/) for interactive SVG rendering, [frappe-gantt](https://frappe.io/) for Gantt chart functionality, and [sass](https://sass-lang.com/) for seamless and maintainable styling.

By integrating the Gantt chart with the application's state, this enabled real-time updates and synchronization with the project data.


## Moment.js

Moment.js is a popular JavaScript library that provides extensive date and time manipulation capabilities. In the context of the Frappe Gantt chart, Moment.js is used to handle various date-related tasks and calculations, making it easier to work with time-based data in the chart.

Here are a few key functionalities of Moment.js within the Frappe Gantt chart:

1. Parsing and Formatting: Moment.js allows you to parse date and time strings into JavaScript Date objects and format them according to specific patterns. This is useful for converting date data from various sources into a standardized format that the Gantt chart can understand and display consistently.

1. Date Arithmetic: Moment.js provides a range of functions to perform arithmetic operations on dates. This includes adding or subtracting time intervals, such as days, weeks, months, or years, which is crucial for calculating durations or adjusting dates in the Gantt chart.

1. Date Comparison: With Moment.js, you can easily compare dates to determine their order, check if one date is before or after another, or find the difference between two dates. This functionality is important for sorting tasks in the Gantt chart based on their start and end dates, or for handling interactions between different tasks.

1. Displaying Relative Time: Moment.js allows you to display time in a human-readable manner, such as showing how long ago an event occurred (e.g., "3 hours ago" or "2 days ago"). This feature is useful for presenting time-related information in a user-friendly way within the Gantt chart.

Overall, Moment.js simplifies the handling and manipulation of dates and times, enabling the Frappe Gantt chart to accurately represent and interact with time-based data. It provides a rich set of functionalities that assist in parsing, formatting, calculating, comparing, and displaying dates and times, making it an essential tool for managing temporal aspects within the chart.