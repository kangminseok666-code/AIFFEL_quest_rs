# AIFFEL_quest_rs
cd ~/Desktop
git clone https://github.com/kangminseok666-code/AIFFEL_quest_rs.git
cd AIFFEL_quest_rs
for name in 01_주제1 02_주제2 03_주제3 04_주제4 05_주제5; do
  mkdir -p MainQuest/MainQuest_$name
  cp ~/Downloads/README.md MainQuest/MainQuest_$name/
done

for name in 01_주제1 02_주제2; do
  mkdir -p Exploration/Exploration_$name
  cp ~/Downloads/README.md Exploration/Exploration_$name/
done

for name in 01_주제1 02_주제2; do
  mkdir -p DeepDive/DeepDive_$name
  cp ~/Downloads/README.md DeepDive/DeepDive_$name/
done
# AIFFEL_quest_rs
아이펠 AI 리서처 과정의 퀘스트를 모아 둔 레포지토리입니다.

## 레포지토리 구조
```bash
AIFFEL_quest_rs
├── MainQuest
│   ├── MainQuest_01_주제1
│   │   └── README.md
│   └── MainQuest_02_주제2
│       └── README.md
├── Exploration
│   └── Exploration_01_주제1
│       └── README.md
└── DeepDive
    └── DeepDive_01_주제1
        └── README.md
```
git status
git add .
git commit -m "레포지토리 구조 구성"
git push
