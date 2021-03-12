# **Podfile**
Met het aanmaken van het project of een nieuwe versie kan het zijn dat de Podfile is veranderd.
wat je dan moet doen is het volgende:

Zoek in (/ios/podfile):
`  use_flipper!
  post_install do |installer|
    flipper_post_install(installer)
  end
end`

En vervang het met het volgende:
`use_flipper! ({'Flipper-Folly'=>'2.3.0'})
  post_install do |installer|
    flipper_post_install(installer)
  end
end`