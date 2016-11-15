**Grid (Map/World)**
* consists of ??cells

**Cell** 
* has ??terrain (e.g. ??water, ??land)

**Country** 
* has a set of ??cells

**City** 
* belongs to a ??country
* occupies whole ??cell

**Resource**
* ??amountable
* has ??weight per ??unit
* has ??volume per ??unit

**Building/Construction**
* belongs to a ??cell
* has ??area
* requires ??technology/blueprint
* requires ??workers

**Resource Quarry**
* is ??construction
* produces ??resources
* needs to be placed on ??resource ??source

**Resource source**
* has ??resource
* belongs to a ??cell
* has f(current amount) -> new amount - function of renewability

**Factory/Production**
* has input ??resources
* has output ??resources
* is ??construction

**Worker/Human**
* has ??skills
* has ??education
* has ??age
* has ??medical ??state
* has static function of death prob (of ??medical ?? state, ??age, ??external factors, e.g. ??crime ??level, ??ecology)

**Connection**
* connects two ??cells
* has ??transport ??type
* belongs to a ??company
* has ??allowance policy
* has ??capacity
* has ??queue to enter if ??capacity reached

