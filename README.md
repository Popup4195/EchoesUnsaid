# EchoesUnsaid
EchoesUnsaid

# Tech stack
| Layer | Technology | Usage |
| ----  | -----------|-------|
| Mobile | React Native(Expo SDK) | A single codebase for iOS and Android: Expo handles audio recording, location and camera permissions |
| Web | Next.js(Tailwind CSS) | One-click deployment on Vercel, map viewing + share link |
| database | Supabase(PostgreSQL + PostGIS) | Location Query (PostGIS), free |
| files storage | Supabase Storage | Audio files and image storage, with direct upload and access control (public/private) |
| Map | react-native-maps(Google Maps API) | Displaying audio locations on the mobile map, free allowance |
| AI tags |  OpenAI Whisper + GPT-4o Audio | Extract scene tags from the audio-to-text transcription (#rain #cafe #kiwi_bird) |
| User authentication | Supabase Auth(email + Google) | Built into Supabase, with no additional configuration required, and support for one-click login via Google OAuth |
* web and AI tags modules are second stage
* JavaAcript + SQL

