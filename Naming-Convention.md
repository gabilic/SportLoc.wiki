Here are rules on how and in what form to write names of variables, methods, element IDs and other. Please adhere to this guidelines so that we can be more effective and spend less time in search.

## Java
* **Classes and Interfaces** - should be nouns and have starting letter of each word capitalized. Use whole words and example of this practice are _EventDetailsActivity_ and _WebServiceCaller_
* **Methods** - should be verbs that start with lowercase letter and have every next word letter capitalized. Examples would be _setupViewPager_ and _resetPassword_
* **Variables** - should be written lowercase and have every next word letter capitalized if you need to expand it. In that way there are phonetically identical to methods with examples _location _and _creatorUsername_
* **Constants** - should be entirely uppercase and separated by underscore with examples like _CONSTANT_VARIABLE_ and _MAXIMUM_HEIGHT_

## XML
* Recycler view - **rv** : _rv_event_list_
* Scroll view - **sv** : _sv_button_scroll_
* Text view - **tv** : _tv_title_
* Edit text - **et** : _et_password_
* Button - **btn** : _btn_join_leave_request_
* Image view - **iv** : _iv_logo_
* Check box - **cb** : _cb_end_time_
* Spinner - **spn** : _spn_gender_
* Switch - **sw** : _sw_show_password_
* Image Button - **imb** - _imb_vote_
* Floating Action Button - **fab**


## Layout
* Activity - **activity** : _activity_user_profile_
* Fragment - **fragment** : _fragment_participants_
* Dialog - **dialog** : _dialog_change_settings_
* Item -  **item** : _item_approved_user_

## Other
* Resource files should be in plural, for example _strings.xml_, _styles.xml_, _colors.xml_ or _attributes.xml_
* IDs of strings in _strings.xml_ resource file should be in **alphabetic order**. Put prefixes of things you want to designate if they can be applied in the following order: _layout_view_name_ (Examples: _main_btn_account_, _login_tv_password_).
* Image names should be lowercase and separated with underscore that look like _ic_launcher.png_ and _app_logo.png_
* Separate states with underscore and state name. This could be _btn_normal_pressed_ or _btn_normal_disabled_

For more information visit this [this link](https://github.com/ribot/android-guidelines/blob/master/project_and_code_guidelines.md).