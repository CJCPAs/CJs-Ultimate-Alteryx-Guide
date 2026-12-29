# Spatial Tools

[Home](../../../README.md) > [Tools Reference](../README.md) > Spatial

---

Tools for locations, distances, and areas. *Written December 2026. Option labels vary by version, and the examples have not been run in Designer.*

| Tool | Purpose |
|------|---------|
| Create Points | Makes a point from longitude and latitude |
| Distance | Distance between two spatial objects on the same record |
| Find Nearest | For each target, the closest objects in a second list |
| Trade Area | A circle (radius) or drive-time area around a point |
| Spatial Match | Which points fall inside which areas |
| Spatial Info | Area, length, center, and other facts about an object |
| Poly-Build | Builds lines or areas from points |

See [Spatial](https://help.alteryx.com/current/en/designer/tools/spatial.html). Drive-time options need extra licensed data. In-Database tools do not support spatial data.

---

## Before You Start

- **X is longitude and Y is latitude.** People usually say "lat, long", the other way round. Houston is X = -95.3698, Y = 29.7604. If you swap them, the point is not in Texas
- **Longitude in the United States is negative.** A missing minus sign puts your customers in Asia
- **Addresses need geocoding first.** Create Points needs coordinates. A ZIP code's center can be miles from the real address
- **Location data can be personal data.** Home addresses and employee locations need the same care as other private data

---

## Example: Which Office Is Closest?

| City | Longitude (X) | Latitude (Y) |
|------|---------------|--------------|
| Houston | -95.3698 | 29.7604 |
| Dallas | -96.7970 | 32.7767 |
| San Antonio | -98.4936 | 29.4241 |

Customer in San Antonio; offices in Houston and Dallas.

```
[Customers]──[Create Points]──T─┐
                                ├─[Find Nearest: 1, max 300 miles]
[Offices]────[Create Points]──U─┘
```

| Office | Straight-line distance |
|--------|------------------------|
| **Houston** | about 189 miles |
| Dallas | about 252 miles |

These were computed with a standard formula that treats the earth as a sphere. Designer uses a more exact shape, so its figures will differ slightly.

- Straight-line distance is shorter than road distance. **Do not use it for mileage reimbursement or tax mileage**
- With a maximum of 150 miles, this customer gets no match. Compare customer counts before and after, so that no one disappears

---

## Example: Customers Inside a Territory

```
[Offices]────[Create Points]──[Trade Area: 200 miles]──Universe─┐
                                                                ├─[Spatial Match]
[Customers]──[Create Points]────────────────────────────Targets─┘
```

The San Antonio customer is inside the 200-mile circle around Houston (189) and outside the one around Dallas (252).

- **Circles overlap.** A customer inside two territories comes out twice, and so does their revenue. Compare the count of distinct customers before and after
- Decide on a rule for overlaps, such as nearest office wins, before anyone is paid on the result

---

## Formula Functions

`ST_CreatePoint(x, y)` and `ST_Distance(object1, object2, "Miles")` do simple jobs without extra tools. See [Spatial Functions](https://help.alteryx.com/current/en/designer/functions/spatial-functions.html) for units and names.

---

[← Developer Tools](../Developer/README.md) | [Tools Reference](../README.md)
