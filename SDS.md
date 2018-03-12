# SDS - Software Design Specification

## System Structure
<img src="http://www.interload.co.il/upload/259142.jpg" width="400">



## UML Diagrams
- Use Case Diagram
<a href="https://ibb.co/gdsArQ"><img src="http://www.interload.co.il/upload/6942359.jpg" alt="use_case" border="0"></a>

- Sequence Diagram
<img src="http://www.interload.co.il/upload/8465432.jpg" width="800">

## Risk Management
| | Risk   | Severity   | Response  |
|-|:------:|:----------:|----------:|
|1|writing in a new language| medium| independent learning|
|2|lack of knowledge in working with image processing| high | independent learning before starting the project, use help of the instructor, the lecturers and students who have knowledge and using the Internet|
|3| connection failed between the skimmer and transmitter| high | we will work with a quality component and avoid it|
|4| difficulty in understanding existing code| medium| studying the existing code that we will use first|
|5| the image transmission from the receiver will be of low quality | high | we will make sure that the transmission will be quality, or that we will change the image processing position so that it is done on the drone itself|
|6| The drone distance from the ground will affect image quality | high | we will replace the camera with a higher quality camera|
|7| Loss of connection between the software and the transmitter | high | taking manual control over the drone|
|8| invalid identification of the object | high | replacement algorithm for image recognition or module replacement|
|9| Loss of the entire connection with the drone| medium | we will define that the drone "will return home" |

