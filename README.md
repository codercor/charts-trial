# Multi-channel data charts

A React and TypeScript demo for generating, saving and replaying several streams of random values. Each value maps to a consistent bar color, so loading a saved dataset recreates the same color pattern.

![Chart with simulated channels](images/Chart.png)

## Try it locally

~~~sh
npm install
npm run dev
~~~

Open the Vite URL, choose a channel count and start the timer. Stop it after a few updates, then save the data as JSON. Load that file again using the file picker or drag it onto the load control.

![Channel and timer controls](images/ControlButtons.png)

## Code map

- [App.tsx](src/App.tsx) owns the timer, channel count and data arrays. Changing the channel count adjusts the arrays.
- [Chart.tsx](src/components/Chart/Chart.tsx) renders a series. [ItemChart.tsx](src/components/Chart/ItemChart.tsx) maps each value to a bar and color.
- [DataControls.tsx](src/components/Chart/DataControls.tsx) handles JSON export and import.

<details>
<summary>Original implementation screenshots</summary>

![Source tree](images/FolderStructure.png)
![App state](images/AppStates.png)
![Updating channel count](images/useEffect.png)
![Chart rendering, part one](images/Chart1.png)
![Chart rendering, part two](images/Chart2.png)
![Bar color calculation](images/ItemChart.png)
![Save and load controls](images/DataControls.png)

</details>
