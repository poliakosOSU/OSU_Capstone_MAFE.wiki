Forms in this app are defined by JavaScript objects found in the file FormDefs.js

This file has the following structure:
```JavaScript
const FORM_DEFS = {
    form_name: {
        table: 'database_table_name',
        header: 'Title text at the top of the form page.',
        cards: [
            {
                collapsable: boolean, // true or false, if true the card header can be clicked to collapse the card
                collapsed: boolean, // true or false, if true the card starts collapsed when the form is created
                sections: [
                    {
                        header: 'Header text found at the top of a section',
                        inputs: [
                            {
                                id: 'unique_html_id_attribute', // used to explicitly set the id of an input, if left out then the id will automatically be set to the column_name
                                column_name: 'database_column_name', // must line up with the column name set in the excel files if the value is to be stored when saved
                                label: 'Text which labels this input',
                                invalid_feedback: 'Text which appears under an invalid input.',
                                html_element: 'input',
                                readonly: boolean, // makes the input uneditable but still saves the value on submit
                                disabled: boolean, // unless the input is also set to disabled
                                html_attributes: { // these can be any valid HTML attributes
                                    type: 'number',
                                    step: 0.01,
                                    min: 0,
                                    max: 120,
                                    ...
                                }
                                data_attributes: { // these can be any values which need to be attached to the input for other code to look at
                                    prev_action: 'prepend', // either prepend or replace, more below
                                    ...
                                }
                            },
                            {
                                id: 'unique_html_id_attribute',
                                column_name: 'database_column_name',
                                label: 'Text which labels this input',
                                invalid_feedback: 'Text which appears under an invalid input.',
                                html_element: 'select',
                                default_option: 'Text for the initial value of the select',
                                html_attributes: {
                                    valid_html_attribute: value_for_that_attribute,
                                    ...
                                },
                                data_attributes: { 
                                    prev_action: 'replace',
                                    options_list: 'ListName', // this value sets the list in StaticData.DataLists which will get loaded into the select 
                                },
                            },
                            {
                                column_name: 'database_column_name',
                                label: "Text which labels this input",
                                disabled: boolean,
                                html_element: "textarea",
                                html_attributes: { rows: 3 },
                                data_attributes: { prev_action: 'replace' },
                            },
                            {
                                modal: true,
                                modal_id: 'modal_element_html_id',
                                label_id: 'label_html_id',
                                title: 'Modal title text',
                                text: 'Modal body text',
                                buttons: [
                                    {
                                        id: 'button_html_id',
                                        text: 'Button text',
                                        context_class: 'bootstrap_context_class',
                                    },
                                    {
                                        id: 'button_html_id',
                                        text: 'Button text',
                                        context_class: 'bootstrap_context_class',
                                    },
                                ],
                            },
                            {
                                raw_html: '<div>example</div>',
                            },
                            ...
                        ]
                    }, // end of section comment
                    ...
                ]
            }, // end of card comment
            ...
        ],  
    }, // end of form comment
    ...
}
Object.freeze(FORM_DEFS);
```
Certain fields require particular values:

* `table` should be the same as the table name set in the ODK-X excel file.
* `html_element` can be either `input`, `select`, or `textarea`. This value is not needed if either `modal` is set to `true` or `raw_html` is set to some value.
* `prev_action` can be either `replace` or `prepend`. Replace will set the actual value of the input to the value found when previous data for that tree is loaded. Prepend will add the little green bubble above the input.
* `options_list` should be the same as one of the objects defined in StaticData.js's DataLists object.
* `raw_html` just directly inserts whatever its value is as html into the form. Intended to be a temporary fix for things which aren't supported by the formbuilder yet. (As a side note, JavaScript lets you use either ' or " to enclose strings. For this property it would be good to use ' as html attributes use " which would have to be escaped with a \ if using " to enclose the property's value.

After we define FORM_DEFS we call Object.freeze on it so the object can't be modified elsewhere in the code. This is not strictly necessary but it prevents you from making changes to the FORM_DEFS object after it is created.