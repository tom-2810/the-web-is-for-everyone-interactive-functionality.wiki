# Lighthouse

Rapport van de projecten pagina.

![image](https://user-images.githubusercontent.com/112861614/230274054-7025e625-dc4f-40b6-b8f5-9a703be0185c.png)

![image](https://user-images.githubusercontent.com/112861614/230274212-79d4aa31-1ca5-4b3c-ab48-b1d45f6a0f33.png)

![image](https://user-images.githubusercontent.com/112861614/230274254-c6b32804-f44c-46f8-a2e3-42a9fa909621.png)

# Handmatige test

## Tabben

Omdat je geen interactieve elementen binnen andere interactieve elementen mag plaatsen, heb ik op een hacky maniertje twee overlappende links aangemaakt. De eerste maak ik absoluut en zo groot als de section.

```ejs
<section class="project">
                    <img class="open-icon" src="/images/svg/open.svg" alt="">
     ---------------> <a class="to-toolboard" href="/toolboard?id=<%= url.id %>" title="Open <%= url.url %> van <%= url.website.titel %> op het Toolboard"></a>

                    <div class="project-summary">
                        <img width="54" src="<%= `${faviconAPI}${url.url}/&size=256` %>" alt="">
                        <h3>
                        <%= url.website.titel %>
                    </h3>
     ---------------> <a href="<%= url.url %>">
                        <%= url.url %>
                    </a>
                    </div>

                    <% let progress; %>
                         <% if (url.checks.length != 0) { %>
                            <% progress = url.checks[0].succescriteria.length %> 
                            <% } else { %>
                                <% progress = 0; %>
                                <% } %>

                    <div class="project-progress">
                        <progress value="<%= progress %>" max="64"></progress>
                    <p><%= progress %> van de 64</p>
                    </div>
                    
                    
                </section>

![image](https://user-images.githubusercontent.com/112861614/230274446-9349c228-23c3-47d9-80ba-3ec58a299e20.png)
