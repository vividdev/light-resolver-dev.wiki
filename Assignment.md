# Light Shelf and Electrical Component Optimization

![Pasted image 20221124131629](https://user-images.githubusercontent.com/48008467/203786282-2bd26e46-614f-4a42-b265-5aa0292eb384.png)

## Overview

The furniture product is modular bookcase consisting of sections. Section always starts from floor. Each section is divided vertically in subsections separated by a shelf. So in practice, a section is one column of shelves and has bookcase walls (intermediate/outer) on either side.

Composition can have different height based on number of shelves, shelves are always positioned in fixed height so that shelves in adjacent sections have matching distance from floor.

See product configurator here:
https://mdf-weu.azurewebsites.net
Select MINIMA 3.0 product ->
Select Build Customized combination ->
Add some sections ->
Go to Lights tab ->
Add some lights

### Electrified components

Some or all of the bookcase shelves can be replaced with shelves containing built-in lights. There are multiple rules how these light shelves can be placed within the configuration:

- 30cm wide shelf doesn't have a light version
- Any shelf can be replaced with light shelf  if max wattage is not exceeded
- Power is provided from each outer bookcase wall, each wall will provide 100W
- Use power from second outer wall only if total consumption exceeds 100W
- Power is transmitted via different types of shelves to adjacent left/right shelf

User only places the lights to shelves where they want. All other electrical system components are automatically calculated whenever product composition changes, preferring to
- use only one outer wall as electrical connection
- minimize the price of electrical system components
	- in this case, outer wall will in reality always be expensive enough that no amount of shelves will counter the cost of using two electrified outer walls instead of shelf components.
- For purposes of this programming test, you can consider that maximum amount of sections is 12.

You can see electrical component codes in the Lights tab. These codes are evaluated at runtime whenever product composition changes.

![Pasted image 20221124131941](https://user-images.githubusercontent.com/48008467/203786369-df72b2ca-a96e-4d57-bc72-49fc035452cc.png)

Link to the saved configuration above: https://mdf-weu.azurewebsites.net/VividWeb?configid=YXQYH

##### Different electrified component types
- E: Standard shelf with no electrical components
	- default shelf if not replaced by shelf with electrical components
- A1: Left electrified outer wall (intermediate section walls don't have electrified versions)
	- contains electrical plug to connect to wall socket.
- A2: Right electrified outer wall (intermediate section walls don't have electrified versions)
	- contains electrical plug to connect to wall socket.
-  G1: Left end shelf with  connector and light (electrified shelf)
	- can be inserted only next to left outer wall
- G2: Right end shelf with connector and light (electrified shelf)
	- can be inserted only next to right outer wall
- F1: Left end shelf with connector (electrified shelf)
	- no light, can be inserted only next to left outer wall
- F2: Right end shelf with connector (electrified shelf)
	- no light, can be inserted only next to right outer wall
- H:  Intermediate shelf with light (electrified shelf)
	- must have adjacent electrified shelf at least on one side.
	- cannot be used to connect electrical circuit to outer walls.
- E+I: Intermediate shelf with electrical connection from left to right (electrified shelf)
	- no light, must have adjacent electrified shelf at least on one side.

##### Power consumption
- 60cm shelf with light: 6,5W
- 90cm shelf with light: 10W
- 120cm shelf with light: 13,5W


## Assignment

Create a resolver that takes input of **bookcase furniture configuration in json format**. Json can contain any kind of product configuration of the bookcase. Resolver should output json similar to input, you can use input as a base for output, then add following fields:

- shelves:
	- "type",  corresponding value similar to real product configurator
	- "side", which side the 
- outer wall entries:
	- "type", leave empty if not electrified, otherwise typecode
	- "wattage", power consumption

Prove resolver functionality via few unit tests comparing output json to expected result.

Use ASP.NET and C# for implementation. Doesn't matter which ASP.NET version, can be latest, FrameWork 4.8 or anything between. Any version of C# is also ok.

This project uses a template repository. Here's instructions how to create a repository from a temple.
https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template
Before creating your commits, pay attention to commit quality, both contents and description.

##### Example of input json

    //"sections" array is defined as left-to-right (index 0 is left-most section)
    //"shelves" array is defined as bottom-to-top (index 0 is bottom-most shelf)
    {
        "leftOuterWall": {},
        "rightOuterWall": {},
        "sections": [
            {
                "width": 90,
                "shelves": [
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": true
                    }
                ]
            },
            {
                "width": 90,
                "shelves": [
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": true
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": true
                    }
                ]
            },
            {
                "width": 90,
                "shelves": [
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": true
                    },
                    {
                        "hasLight": true
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": true
                    }
                ]
            },
            {
                "width": 90,
                "shelves": [
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": true
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": false
                    },
                    {
                        "hasLight": true
                    },
                    {
                        "hasLight": true
                    }
                ]
            }
        ]
    }

#### Extra task
You can ignore this use case if you want.
Validate input for cases where lights have been placed in invalid positions. In this case, assume that input contains shelf height information also so data model can support cases such as this: 

![Pasted image 20221124143148](https://user-images.githubusercontent.com/48008467/203786442-4c3dc161-47d2-4fc1-9744-19503a29fa9b.png)
