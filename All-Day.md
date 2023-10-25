1、<b>UI renderings</b>
<br/>
<img src="https://github.com/berlin0613/LoadMoreWrapper/assets/141794926/ff1d7633-027d-4699-8c5d-40287b228493" width="160px" height="320px" style="display:block" />
<img src="https://github.com/berlin0613/LoadMoreWrapper/assets/141794926/df133745-4d71-4a09-bc9b-dcd3132c1581" width="160px" height="320px" style="display:block" />
<img src="https://github.com/berlin0613/LoadMoreWrapper/assets/141794926/a3a2ab4b-4ab0-44ae-9d2b-21f1fcfedc21" width="160px" height="320px" style="display:block" />
<img src="https://github.com/berlin0613/LoadMoreWrapper/assets/141794926/0a1fe875-74a7-4d2f-aceb-8f749a4e7eea" width="160px" height="320px" style="display:block" />
<br/><br/>
2、<b>Introduction</b>
<p>In the old Spaces, users were unable to indicate a specific start and end time on the Availability Map, which defaulted to 30-minute periods. Desks were thus typically configured for an all-day (24 hour) reservation, which would be made regardless of the actual times indicated in the Availability Map.</p>
<p>In the New Spaces, all bookings require the user to specify a start and end time. This provides more flexibility to the user and enables a better check-in experience (if configured).</p>
<p>Some organizations or locations do not need or want this flexibility, as the all-day reservation is their default and only desired type of reservation. For these users, having to manually set the reservation start and end time is an unnecessary extra step.</p>
<br/><br/>
3、<b>Workflow Overview</b>
<p style="text-indent:3em;">3.1、There will be a CMS Campus Global setting to configure Standard Booking Durations​</p>
Note: for the initial implementation there will be 1 standard booking duration that can be configured. However, this will be built know we will want to accommodate multiple different durations in the future (e.g., All Day, Morning, Afternoon, etc.).
<br/><br/>
<p>3.2、There will be a CMS setting per Campus and Space Type that, when enabled, allows that Space Type to only be booked for a preconfigured Standard Booking Duration</p>
<p>3.3、When the Availability Map loads:​</p>
a.For Spaces enabled with the Standard Booking Duration, the Map will display availability for that duration​
<br/>
b.For Spaces without the Standard Booking Duration (i.e., existing workflow), the Map will display availability for the duration indicated by the start and end time selectors of the Availability Map
<br/><br/>
<p>3.4、If the user selects a Standard Booking Duration Space Type from the search screen (slide-up drawer), the start and end time that is set in the Availability Map is automatically set to the configured duration and the search is executed for this duration​</p>
<p>3.5、When the user selects a Space that uses the Standard Booking Duration, the start and end time that is set in the Availability Map is ignored – the booking duration is automatically set to the configured duration and the user will be unable to change the booking duration – as such, this feature is only for locations that do not want to provide any flexibility in the booking duration for the selected Space Type</p>
a.However, other Space Types (e.g., Meeting Rooms) may still be configured to be bookable for any duration
<br/><br/>
4、<b>Function breakdown</b>
<br/>
<img src="https://github.com/berlin0613/LoadMoreWrapper/assets/141794926/8854e050-8514-444a-ae14-304e3413d6f4" width="420px" height="120px" style="display:block" />
<br/>
<img src="https://github.com/berlin0613/LoadMoreWrapper/assets/141794926/42feff98-0149-4679-9d53-4361bb092eb5" width="420px" height="200px" style="display:block" />
<br/><br/>
5、<b>Function implementation</b>

<br/><br/>
6、<b>API Design</b>
<br/>

<br/><br/>
7、<b>Flow chart</b>
<br/>