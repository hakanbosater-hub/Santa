# Competitive Analysis & Journey Map (Module 2)

> **Module 2 · Lab 2, ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md`, part of your submission.
> Do the lab in the **Module 2 · Lab 2 Guide** (linked from the Module 2 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

- # Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** The Route Driver
- **Goal, what is this user ultimately trying to achieve?:** Complete every delivery quickly and accurately with minimal administrative effort so they can stay focused on the route.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** While standing at a customer's doorstep with a package in one hand and poor signal strength, they must navigate multiple screens to mark a delivery complete, only to discover the app may fail to sync, upload proof of delivery, or even lose route information entirely. As a result, they fall back on screenshots, paper manifests, and calls to dispatch.
- **External tools, the outside platforms or tools the user is forced to use:** paper manifest
Call or text 
or Personal route knowledge
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Call or text dispatch when information is missing

Contact dispatch to retrieve lost stops after crashes.
Confirm route reassignments that have not appeared in the app.
Verify delivery status when synchronization delays create uncertainty.

Retake proof-of-delivery photos

Repeat photo uploads multiple times because success or failure is unclear.
Keep photos on the device as evidence until confirmation is received.
- **Core frustration, the exact moment the process feels most “broken”:** The driver is standing at a customer's doorstep, package in one hand, trying to complete a delivery. They tap through multiple screens, take a proof-of-delivery photo, and then the app stalls, fails to upload, loses signal, or crashes. At that moment, they don't know whether the delivery was recorded, whether the photo was saved, or whether they'll have to do it all again.
- **The evidence, a specific quote or behavior from the research that proves this:** "I screenshot my route every morning as a backup." - Driver, rural routes (UXR-06)
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** ROUTE START                 EN ROUTE                    AT THE DOOR                 ROUTE COMPLETE
     |                          |                             |                            |
     V                          V                             V                            V
[1] Trusted Route -> [2] Confident Navigation -> [3] One-Tap Delivery -> [4] Verified Completion

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Future State Journey Map - Route Driver</title>

<style>

body{
    font-family: "Segoe UI", sans-serif;
    background:#f5f7fa;
    margin:40px;
    color:#333;
}

h1{
    text-align:center;
    color:#0058A3;
    margin-bottom:10px;
}

.subtitle{
    text-align:center;
    max-width:1000px;
    margin:auto;
    color:#666;
    line-height:1.6;
    margin-bottom:50px;
}

.timeline{
    display:flex;
    gap:20px;
    justify-content:center;
    align-items:stretch;
    flex-wrap:wrap;
}

.stage{
    width:280px;
    background:white;
    border-radius:16px;
    box-shadow:0 4px 14px rgba(0,0,0,0.08);
    overflow:hidden;
}

.header{
    padding:18px;
    color:white;
    font-weight:600;
    font-size:18px;
}

.stage1 .header { background:#0058A3; }
.stage2 .header { background:#0C7C59; }
.stage3 .header { background:#D97706; }
.stage4 .header { background:#7C3AED; }

.content{
    padding:20px;
}

.section{
    margin-bottom:18px;
}

.label{
    font-size:12px;
    text-transform:uppercase;
    font-weight:700;
    color:#777;
    margin-bottom:5px;
}

.text{
    line-height:1.5;
}

.arrow-row{
    text-align:center;
    margin:25px 0;
    font-size:24px;
    color:#999;
    font-weight:bold;
}

.advantages{
    margin-top:50px;
    background:white;
    padding:25px;
    border-radius:16px;
    box-shadow:0 4px 14px rgba(0,0,0,0.08);
}

.advantages h2{
    color:#0058A3;
    margin-top:0;
}

.advantages ul{
    line-height:1.8;
}

.footer{
    margin-top:30px;
    text-align:center;
    color:#666;
    font-style:italic;
}

</style>
</head>

<body>

<h1>Future State Journey Map</h1>

<div class="subtitle">
<strong>Persona:</strong> Route Driver<br>
<strong>Goal:</strong> Complete every delivery quickly and accurately with minimal administrative effort so they can stay focused on the route.<br><br>

<strong>Product Strategy:</strong> Reclaim operational simplicity by stripping away legacy noise and making the platform the fastest and most reliable tool for daily delivery work.
</div>

<div class="timeline">

    <div class="stage stage1">
        <div class="header">1. Trusted Route</div>
        <div class="content">

            <div class="section">
                <div class="label">User Action</div>
                <div class="text">Open app → Access full route instantly, online or offline.</div>
            </div>

            <div class="section">
                <div class="label">Internal State</div>
                <div class="text">"I don't need screenshots or paper backups."</div>
            </div>

            <div class="section">
                <div class="label">Pain Point Addressed</div>
                <div class="text">Routes disappear when connectivity is lost.</div>
            </div>

        </div>
    </div>

    <div class="stage stage2">
        <div class="header">2. Confident Navigation</div>
        <div class="content">

            <div class="section">
                <div class="label">User Action</div>
                <div class="text">Follow route → Receive real-time updates automatically.</div>
            </div>

            <div class="section">
                <div class="label">Internal State</div>
                <div class="text">"The route I see is the route I should follow."</div>
            </div>

            <div class="section">
                <div class="label">Pain Point Addressed</div>
                <div class="text">Delayed synchronization causes stale route information.</div>
            </div>

        </div>
    </div>

    <div class="stage stage3">
        <div class="header">3. One-Tap Delivery</div>
        <div class="content">

            <div class="section">
                <div class="label">User Action</div>
                <div class="text">Mark delivered → Complete stop in a single action.</div>
            </div>

            <div class="section">
                <div class="label">Internal State</div>
                <div class="text">"The app keeps up with the pace of my day."</div>
            </div>

            <div class="section">
   

