Welcome to the Gloss-buttons-theme wiki!


Theme your [custom button cards](https://github.com/custom-cards/button-card) for home assistant dashboards..!!

Refer this thread to get help on your coding as I only create by learning users project and not an expert on this 

[Help](https://community.home-assistant.io/t/fun-with-custom-button-card/238450/397)


`color: black
color_type: card
aspect_ratio: 2/1
entity: light.sofa_lamp_1
name: Sofa Lamp 1
state:
  - value: 'on'
    styles:
      card:
        - background-image: url('/local/images/button_b1.png')
        - background-size: cover
        - border-radius: 0%
        - padding: 4%
      icon:
        - color: var(--button-card-light-color)
    icon: mdi:floor-lamp-dual
  - operator: default
    styles:
      card:
        - background-image: url('/local/images/button_bk1.png')
        - background-size: cover
        - border-radius: 0%
        - padding: 4%
      icon:
        - color: grey
    icon: mdi:floor-lamp-dual-outline
type: custom:button-card
tap_action:
  action: toggle
hold_action:
  action: more-info`