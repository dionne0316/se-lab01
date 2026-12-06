# SOFTWARE FAILURE POSTMORTEM

## 1. Incident Summary
Ariane 5 Flight 501 failed on June 4, 1996, during its first launch. The system involved was the rocket's guidance and navigation system. Shortly after launch, the rocket lost control and was destroyed. This incident resulted in the loss of the rocket and its payload. The failure was caused by an error in the software used by the inertial reference system.

## 2. Root Technical Cause
The main technical cause was a data conversion error in the inertial reference system. A 64-bit floating-point value was converted into a 16-bit signed integer, but the value was too large to fit in the smaller data type. This caused an overflow exception. The system's backup inertial reference unit was also affected because it used the same software. The software was reused from Ariane 4 without properly checking whether it was suitable for Ariane 5.

## 3. Violated Software Attributes & Ethics
The incident affected several important software quality attributes:

- Dependability: The guidance system failed to provide reliable information needed to control the rocket.
- Maintainability: The reused software was not properly reviewed and adapted to the new rocket system.
- Efficiency: The system did not handle the conversion error safely.
- Usability: The system did not provide a safe way for operators to identify and respond to the failure.

The incident also raised concerns about the ACM/IEEE Software Engineering Code of Ethics:

- Public Interest: Engineers must prioritize public safety and avoid putting people and property at unnecessary risk.
- Product: Engineers must ensure that software products meet appropriate standards and are properly tested.
- Judgment: Engineers must make responsible technical decisions and identify possible risks.
- Profession: Engineers must maintain professional standards when developing and testing software.

## 4. Preventive Controls
The following engineering and version-control safeguards could have helped prevent the incident:

1. Proper Testing: Test the software under different operating conditions, including extreme values, before using it in a real rocket launch.
2. Code Review: Review reused software carefully to identify possible errors and compatibility problems.
3. Error Handling: Add checks to detect values that are too large before converting them into smaller data types.
4. Version Control: Use Git to track code changes, review modifications, and maintain stable versions of the software.
5. Independent Backup Testing: Make sure backup systems do not depend on the same faulty software behavior.

This incident shows why careful software testing, proper code review, and responsible engineering decisions are important in developing reliable software.
