Welcome to the fantastic-engine wiki!

Quick Start

Embed the following code anywhere you want on your page.

` <script type="module" crossorigin src="./assets/index-433fa0a1.js"></script>`
 `<div data-widget="webform">`
          `<script type="text/props">`
            `{`
                `"multistep": true,`
                `"openText": "Register for the event in 60 seconds",`
                `"splash": {`
                    `"eyebrow": "Join the Solar Revolution",`
                    `"headline": "Shine a light on your solar experience in just 60 seconds",`
                    `"subline": "Help Us Brighten Your Solar Journey: Take Our Quick Survey Toda",`
                    `"body": "Your insights are a beacon for us! If you're a customer who's gone solar, we want to hear from you. Spare just 60 seconds of your time to complete our survey. Help us make the solar transition smoother for everyone",`
                    `"buttonText": "Show me the survey!"`
                `},`
                `"form": {`
                    `"action": "https://hooks.zapier.com/hooks/catch/000000/ABCD12345/",`
                    `"method": "POST",`
                    `"submitText": "Submit",`
                    `"fields": [`
                        `{`
                            `"name": "topics",`
                            `"label": "What topics are you interested in?",`
                            `"type": "checkbox",`
                            `"attributes": {`
                                `"required": true,`
                                `"aria-label": "What are you interested in"`
                            `},`
                            `"options": [`
                                `{`
                                    `"value": "art",`
                                    `"label": "Art"`
                                `},`
                                `{`
                                    `"value": "science",`
                                    `"label": "Science"`
                                `},`
                                `{`
                                    `"value": "technology",`
                                    `"label": "Technology"`
                                `}`
                            `]`
                        `},`
                        `{`
                            `"name": "firstname",`
                            `"label": "What is your first name?",`
                            `"type": "text",`
                            `"attributes": {`
                                `"required": true,`
                                `"placeholder": "Enter your name",`
                                `"aria-label": "Enter your name"`
                            `}`
                        `},`
                        `{`
                            `"name": "lastname",`
                            `"label": "What is your last name?",`
                            `"type": "text",`
                            `"attributes": {`
                                `"required": true,`
                                `"placeholder": "Enter your family name",`
                                `"aria-label": "Enter your family name"`
                            `}`
                        `},`
                        `{`
                            `"name": "phone",`
                            `"label": "What's your phone number",`
                            `"description": "In case we need to get a hold of you, how can we reach you?",`
                            `"type": "tel",`
                            `"attributes": {`
                                `"required": true,`
                                `"placeholder": "000-000-0000",`
                                `"aria-label": "Enter your phone",`
                                `"pattern": "[0-9]{3}[0-9]{3}[0-9]{4}"`
                            `}`
                        `},`
                        `{`
                            `"name": "email",`
                            `"label": "What's your email address?",`
                            `"description": "We promise not to spam you.",`
                            `"type": "email",`
                            `"attributes": {`
                                `"required": true,`
                                `"placeholder": "Enter your address",`
                                `"aria-label": "Enter your address"`
                            `}`
                        `},`
                        `{`
                            `"name": "notes",`
                            `"label": "Tell us notes",`
                            `"type": "textarea",`
                            `"attributes": {`
                                `"required": true,`
                                `"placeholder": "Describe notes",`
                                `"aria-label": "Enter your notes"`
                            `}`
                        `},`
                        `{`
                            `"name": "referral",`
                            `"label": "How did you hear about us?",`
                            `"type": "select",`
                            `"attributes": {`
                                `"required": true,`
                                `"aria-label": "How did you hear about us?"`
                            `},`
                            `"options": [`
                                `{`
                                    `"value": "search",`
                                    `"label": "Search"`
                                `},`
                                `{`
                                    `"value": "friend",`
                                    `"label": "A Friend"`
                                `},`
                                `{`
                                    `"value": "other",`
                                    `"label": "Somewhere else"`
                                `}`
                            `]`
                        `},`
                        `{`
                            `"name": "company_size",`
                            `"label": "How big is your company?",`
                            `"type": "select",`
                            `"attributes": {`
                                `"required": true,`
                                `"placeholder": "Select your company size"`
                            `},`
                            `"options": [`
                                `{`
                                    `"value": "1-10",`
                                    `"label": "1 to 10"`
                                `},`
                                `{`
                                    `"value": "11-20",`
                                    `"label": "11 to 20"`
                                `},`
                                `{`
                                    `"value": "21-30",`
                                    `"label": "21 to 30"`
                                `}`
                            `]`
                        `},`
                        `{`
                            `"name": "i_agree",`
                            `"label": "Terms & Conditions",`
                            `"type": "checkbox",`
                            `"attributes": {`
                                `"required": true`
                            `},`
                            `"options": [`
                                `{`
                                    `"value": "yes",`
                                    `"label": "I agree to the terms and conditions"`
                                `}`
                            `]`
                        `}`
                    `]`
                `}`
            `}`
          `</script>`
        `</div>`
