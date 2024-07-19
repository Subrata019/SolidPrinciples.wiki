<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-IN style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr;border-width:100%'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:10.1659in'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:10.1659in'>

<p style='margin:0in;font-family:Calibri;font-size:18.0pt'><span
style='font-weight:bold'>Single Responsibility Principle</span></p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'>A class should have
one and only one reason to change, meaning that a class should have only one
job.</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:14.0pt'><span
style='font-weight:bold'>What it means?</span></p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'>A class should be
responsible for only one actor or entity. If a class is catering to multiple
actors/entities, it could be breaking the single responsibility principle.</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:14.0pt'><span
style='font-weight:bold'>Advantages</span></p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt;color:#292929'><span
style='font-weight:bold'>Enhanced readability:</span> small &amp; clean
classes.</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt;color:#292929'><span
style='font-weight:bold'>Improved maintainability:</span> changes are isolated
to specific aspect of the application.</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt;color:#292929'><span
style='font-weight:bold'>Simplified testing:</span> Classes can be tested in
isolation making unit testing more straight forward &amp; reliable.</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt;color:#292929'><span
style='font-weight:bold'>Reduced risk of errors:</span> By isolating
responsibilities, changes to one part of the system will not induces errors in
unrelated areas.</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'><span
style='font-weight:bold'>Better reusability:</span> Classes more focused on a
single responsibility are more likely to be reusable in other parts of the
application.</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:14.0pt'><span
style='font-weight:bold'>Pitfalls</span></p>

<div style='direction:ltr'>


Problem | Description | Solution
-- | -- | --
Over-Fragmentation | Applying SRP too   rigidly can lead to an excessive number of small classes, each handling a   single responsibility. This can make the system fragmented and harder to   navigate, as it might require interacting with many small components. | Balance is key.   Meaningful responsibilities and avoiding creation of too many classes for   minor responsibilities. Group related responsibilities where appropriate.
Increased Complexity | Breaking down   responsibilities can sometimes lead to increased complexity in the codebase.   The interactions between numerous small classes can become complicated. | Ensure that the   design remains understandable. Use descriptive class names and maintain clear   boundaries between responsibilities to keep complexity
Class Explosion | Following SRP can   lead to a proliferation of classes, which might make the codebase harder to   manage and understand. | Regularly review   of design to ensure that classes are not being overly fragmented. Using   composition and well-defined interfaces to keep the number of classes   reasonable.
Difficulty in Identifying Responsibilities | Determining what   constitutes a single responsibility can be subjective and challenging.   Misidentifying responsibilities can lead to classes that are either too broad   or too narrow. | Thoughtful design   and refactoring. Involve multiple perspectives, including peer reviews, to   ensure that responsibilities are correctly identified and assigned.
Refactoring Overhead | Applying SRP might   require significant refactoring of existing code, which can be time-consuming   and introduce new risks. | Apply SRP   incrementally. Refactor the codebase gradually, focusing on one area at a   time to manage risks and reduce overhead.
Potential for Over-Engineering | Striving to adhere   to SRP in every aspect can sometimes lead to over-engineering. This might   involve creating overly complex abstractions for very simple tasks. | Apply SRP   pragmatically. Ensure that abstractions and class separations genuinely   improve maintainability and not just complicate the design.
Increased Indirection | Breaking down   responsibilities might introduce additional layers of indirection which can   sometimes lead to performance concerns or make debugging more difficult. | Ensure that the   added indirection does not adversely impact performance or clarity. Profile   and optimize when necessary.
Misalignment with Other Principles | Striving for SRP   might sometimes conflict with other design principles like the Open/Closed   Principle (OCP) or the Interface Segregation Principle (ISP). | Consider all SOLID   principles together when designing systems. Ensure that the application of   SRP aligns with the overall design goals and principles.



</div>

<p style='margin:0in;font-family:Calibri;font-size:14.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:14.0pt'><span
style='font-weight:bold'>Example Explained</span></p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'>Book class in
WithOutSRP folder violates the single responsibility principle by handling
multiple responsibilities holding book data, saving book data to database,
printing &amp; emailing.</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'>In the refactored
example in WithSRP folder:</p>

<ul type=disc style='direction:ltr;unicode-bidi:embed;margin-top:0in;
 margin-bottom:0in'>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:10.0pt'>The Book class is only
     responsible for holding book data.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:10.0pt'>The BookRepository class is
     responsible for saving book data to a database.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:10.0pt'>The PrintingService class is
     responsible for printing.</span></li>
 <li style='margin-top:0;margin-bottom:0;vertical-align:middle'><span
     style='font-family:Calibri;font-size:10.0pt'>The EmailService class is
     responsible for sending email notifications.</span></li>
</ul>

<p style='margin:0in;margin-left:.375in;font-family:Calibri;font-size:10.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:10.0pt'>By separating these
responsibilities, each class now has a single reason to change, making the
system more modular, maintainable, and easier to understand.</p>

</div>

</div>

</div>

<!--EndFragment-->
</body>

</html>
