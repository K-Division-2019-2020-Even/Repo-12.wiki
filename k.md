# Sub-systems Identified
1. Pen/pencil Holding Unit
2. Motion Control Unit
3. Pen Lifting Unit
4. Indication Unit

## 1. Interaction:

### 1. Pen/pencil Holding Unit:

|Pen/pencil Holding unit|Motion Control Unit|Pen/pencil Lifting Unit|Indication Unit|
|-----------------------|-------------------|-----------------------|---------------|
|Material Interaction|✓|✓|--|
|Data Interaction|--|--|--|
|Spatial Interaction|--|--|--|

### 2. Motion Control Unit:

|Motion Control Unit|Pen/pencil Holding Unit|Pen/pencil Lifting Unit|Indication Unit|
|-------------------|-----------------------|-----------------------|---------------|
|Material Interaction|✓|✓|--|
|Data Interaction|--|✓|✓|
|Spatial Interaction|--|✓|--|

### 3. Pen/pencil Lifting Unit:

|Pen/pencil Lifting Unit|Pen/pencil Holding Unit|Motion Control Unit|Indication Unit|
|-----------------------|-----------------------|-------------------|---------------|
|Material Interaction|✓|✓|--|
|Data Interaction|--|✓|--|
|Spatial Interaction|--|✓|--|

### 4. Indication Unit:

|Indication Unit|Pen/pencil Lifting Unit|Pen/pencil Holding Unit|Motion Control Unit|
|---------------|-----------------------|-----------------------|-------------------|
|Material Interaction|--|--|--|
|Data Interaction|--|--|✓|
|Spatial Interaction|--|--|--|

## 2. Specifications:

### 1. Pen/pencil Holding Unit:

|Pen/pencil Holding unit|Motion Control Unit|Pen/pencil Lifting Unit|Indication Unit|
|-----------------------|-------------------|-----------------------|---------------|
|Material Interaction|1. Hollow cylinder holding pencil 2. Spigot |1. Hollow cylinder holding pen/pencil|--|
|Data Interaction|--|--|--|
|Spatial Interaction|--|--|--|

### 2. Motion Control Unit:

|Motion Control Unit|Pen/pencil Holding Unit|Pen/pencil Lifting Unit|Indication Unit|
|-------------------|-----------------------|-----------------------|---------------|
|Material Interaction|1. Hollow cylinder holding pen/pencil 2. Spigot |1. Hollow cylinder 2. Servo motor|--|
|Data Interaction|--|Based on code checking lifting up and putting down the pen/pencil|1. Turning on yellow LED indicating process is started 2. Turning on blue LED indicating process is continuing 3. Turning on red LED indicating process is terminated|
|Spatial Interaction|--|Total degrees of freedom: 3 ( i.e, 2 degrees of freedom for XY axes motion and one degree of freedom for lifting of pen/pencil|--|

### 3. Pen/pencil Lifting Unit:

|Pen/pencil Lifting Unit|Pen/pencil Holding Unit|Motion Control Unit|Indication Unit|
|-----------------------|-----------------------|-------------------|---------------|
|Material Interaction|1. Hollow cylinder holding pen/pencil|1. Hollow cylinder holding pen/pencil 2. Servo motor|--|
|Data Interaction|--|Based on code lifting up and putting down the pen/pencil|--|
|Spatial Interaction|--|Total degrees of freedom: 3 ( i.e, 2 degrees of freedom for XY axes motion and one degree of freedom for lifting of pen/pencil|--|

### 4. Indication Unit:

|Indication Unit|Pen/pencil Lifting Unit|Pen/pencil Holding Unit|Motion Control Unit|
|---------------|-----------------------|-----------------------|-------------------|
|Material Interaction|--|--|--|
|Data Interaction|--|--|1. Turning on yellow LED indicating process is started 2. Turning on blue LED indicating process is continuing 3. Turning on red LED indicating process is terminated|
|Spatial Interaction|--|--|--|




