# Librerie esterne: VLC per il player universale (legge MKV, AVI, audio Dolby, DTS…).
# VLCKit 4 è la versione con il Picture in Picture (miniplayer). Si usa la 4.0.0 beta 1 (17 dicembre 2026),
# pubblicata da VideoLAN solo per Swift Package Manager: Support/VLCKit.podspec.json punta allo stesso
# pacchetto ufficiale, con la stessa impronta (sha256). Rispetto alla alpha 26 corregge, tra l'altro,
# il video che si bloccava quando un canale cambia formato a metà diretta.
platform :ios, '15.0'
project 'XtreamPlayer.xcodeproj'
use_frameworks!

target 'XtreamPlayer' do
  pod 'VLCKit', :podspec => 'Support/VLCKit.podspec.json'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      config.build_settings['ENABLE_BITCODE'] = 'NO'
      config.build_settings['CODE_SIGNING_ALLOWED'] = 'NO'
    end
  end
end
