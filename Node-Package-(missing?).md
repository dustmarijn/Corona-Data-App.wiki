Dit is een optie voor als je node misschien kapot is gegaan door een migratie.

`cd ios && rm -rf ~/Library/Caches/CocoaPods Pods ~/Library/Developer/Xcode/DerivedData/*; pod deintegrate; pod setup; pod install --repo-update;`