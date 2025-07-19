const { BlockedIP } = require('../models/BlockedIP');

const badWords = ["욕설", "의미없는", "aaaaa", "12345"]; // 추가 가능

async function blockFilter(req, res, next) {
    const ip = req.ip;
    const content = req.body.content || "";
    const isBlocked = await BlockedIP.findOne({ ip });

    if (isBlocked) {
        return res.status(403).send("해당 IP는 차단되었습니다.");
    }

    // 뻘문서 판단 (예시: 너무 짧거나, 금칙어 포함)
    if (content.length < 10 || badWords.some(word => content.includes(word))) {
        await BlockedIP.create({ ip, reason: "뻘문서 생성", until: Date.now() + 1000 * 60 * 60 });
        return res.status(403).send("뻘문서 생성으로 IP가 차단되었습니다.");
    }

    next();
}

module.exports = blockFilter;