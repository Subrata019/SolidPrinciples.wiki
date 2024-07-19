<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-IN style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>


Principle | States | What it means | Advantages | Pitfalls
-- | -- | -- | -- | --
Single   responsibility | A class should   have one and only one reason to change, meaning that a class should have only   one job. | A class should be   responsible for only one actor or entity. If a class is catering to multiple   actors/entities, it could be breaking the single responsibility principle. | Enhanced         readability:         (small & clean classes)     Improved         maintainability:         (changes are isolated to specific aspect of the application)     Simplified         testing:         (Classes can be tested in isolation making unit testing more straight         forward & reliable)     Reduced         risk of errors:         (By isolating responsibilities, changes to one part of the system will         not induces errors in unrelated areas)             Better         reusability:         (Classes more focused on a single responsibility are more likely to be         reusable in other parts of the application) | Over-Fragmentation: Applying SRP too rigidly         can lead to an excessive number of small classes, each handling a         single responsibility. This can make the system fragmented and harder         to navigate, as it might require interacting with many small         components.        Solution: Balance is key. Meaningful    responsibilities and avoiding creation of too many classes for minor    responsibilities. Group related responsibilities where appropriate.         Increased         Complexity:         Breaking down responsibilities can sometimes lead to increased         complexity in the codebase. The interactions between numerous small         classes can become complicated.        Solution: Ensure that the design remains    understandable. Use descriptive class names and maintain clear boundaries    between responsibilities to keep complexity manageable.         Class         Explosion:         Following SRP can lead to a proliferation of classes, which might make         the codebase harder to manage and understand.        Solution: Regularly review of design to    ensure that classes are not being overly fragmented. Using composition and    well-defined interfaces to keep the number of classes reasonable.         Difficulty         in Identifying Responsibilities: Determining what constitutes a single         responsibility can be subjective and challenging. Misidentifying         responsibilities can lead to classes that are either too broad or too         narrow.        Solution: Thoughtful design and refactoring.    Involve multiple perspectives, including peer reviews, to ensure that    responsibilities are correctly identified and assigned.         Refactoring         Overhead:           Description: Applying SRP might          require significant refactoring of existing code, which can be          time-consuming and introduce new risks.      Solution: Apply SRP          incrementally. Refactor the codebase gradually, focusing on one area          at a time to manage risks and reduce overhead.          Potential         for Over-Engineering: Striving to adhere to SRP in every aspect can sometimes lead         to over-engineering. This might involve creating overly complex         abstractions for very simple tasks.        Solution: Apply SRP pragmatically. Ensure    that abstractions and class separations genuinely improve maintainability    and not just complicate the design.         Increased         Indirection:         Breaking down responsibilities might introduce additional layers of         indirection which can sometimes lead to performance concerns or make         debugging more difficult.        Solution: Ensure that the added indirection    does not adversely impact performance or clarity. Profile and optimize when    necessary.         Misalignment         with Other Principles: Striving for SRP might sometimes conflict with         other design principles like the Open/Closed Principle (OCP) or the         Interface Segregation Principle (ISP).        Solution: Consider all SOLID principles    together when designing systems. Ensure that the application of SRP aligns    with the overall design goals and principles.



</div>

<!--EndFragment-->
</body>

</html>
