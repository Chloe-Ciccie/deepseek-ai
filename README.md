export default async function handler(req, res) {
  const { msg } = req.query;
  if (!msg) return res.status(400).send('请输入msg');
  try {
    const r = await fetch('https://api.deepseek.com/chat/completions', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer sk-1f405a48bc944a7f821cc7ea73f383d3' },
      body: JSON.stringify({ model: 'deepseek-chat', messages: [{ role: 'user', content: msg }] })
    });
    const d = await r.json();
    res.send(d.choices[0].message.content);
  } catch(e) { res.status(500).send('AI失败'); }
}
