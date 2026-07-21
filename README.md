# sme-survey
Indian SME Survey - Supply Chain Readiness and EU Export Opportunities
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Indian SME Survey</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;background:var(--surface-0, #f8fafc);color:#0f172a}
.form-wrap{max-width:680px;margin:0 auto;padding:1.5rem 1rem}
.form-header{background:#f1f5f9;border-top:8px solid #2563eb;border-radius:12px;padding:1.5rem;margin-bottom:1rem}
.form-header h1{font-size:18px;font-weight:600;color:#0f172a;margin-bottom:0.5rem;line-height:1.4}
.form-header p{font-size:13px;color:#475569;line-height:1.6}
.form-header .email-badge{display:inline-flex;align-items:center;gap:6px;background:#ffffff;border:0.5px solid #cbd5e1;border-radius:6px;padding:4px 10px;font-size:12px;color:#2563eb;margin-top:0.75rem}
.section-card{background:#ffffff;border:0.5px solid #e2e8f0;border-radius:12px;padding:1.25rem;margin-bottom:1rem}
.section-title{font-size:13px;font-weight:600;color:#2563eb;text-transform:uppercase;letter-spacing:0.06em;margin-bottom:1rem;display:flex;align-items:center;gap:8px}
.section-title .dot{width:8px;height:8px;border-radius:50%;background:#2563eb}
.q-block{margin-bottom:1.25rem}
.q-block:last-child{margin-bottom:0}
.q-label{font-size:14px;font-weight:500;color:#0f172a;margin-bottom:0.5rem;line-height:1.5}
.q-label .req{color:#ef4444}
.q-hint{font-size:12px;color:#64748b;margin-bottom:0.5rem;font-style:italic}
.opt-list{display:flex;flex-direction:column;gap:6px}
.opt{display:flex;align-items:flex-start;gap:8px;padding:8px 10px;border:1px solid #e2e8f0;border-radius:6px;cursor:pointer;background:#f8fafc;transition:border-color 0.15s}
.opt:hover{border-color:#93c5fd}
.opt input{margin-top:3px;accent-color:#2563eb;flex-shrink:0}
.opt-text{font-size:13px;color:#0f172a;line-height:1.4}
.opt-sub{font-size:11px;color:#64748b;margin-top:2px}
.skip-note{display:flex;align-items:center;gap:6px;font-size:11px;color:#854d0e;background:#fef9c3;border:0.5px solid #fef08a;border-radius:6px;padding:6px 10px;margin-top:6px}
.likert-wrap{display:flex;flex-direction:column;gap:4px}
.likert-labels{display:flex;justify-content:space-between;font-size:11px;color:#64748b;margin-bottom:4px;padding:0 2px}
.likert-dots{display:flex;gap:12px;align-items:center;justify-content:space-between;background:#f8fafc;padding:8px 12px;border-radius:6px;border:1px solid #e2e8f0}
.l-dot{display:flex;flex-direction:column;align-items:center;gap:4px;cursor:pointer}
.l-dot input{accent-color:#2563eb}
.l-dot span{font-size:11px;color:#64748b}
.text-field{width:100%;padding:8px 10px;border:1px solid #cbd5e1;border-radius:6px;font-size:13px;background:#ffffff;color:#0f172a;resize:vertical;font-family:inherit}
.text-field:focus{outline:none;border-color:#2563eb}
.nav-row{display:flex;justify-content:space-between;align-items:center;margin-top:1.25rem;padding-top:1rem;border-top:1px solid #e2e8f0}
.btn{padding:8px 18px;border-radius:6px;font-size:13px;font-weight:500;cursor:pointer;border:1px solid #cbd5e1;background:#ffffff;color:#0f172a}
.btn-primary{background:#2563eb;color:#ffffff;border-color:#2563eb}
.btn-primary:hover{background:#1d4ed8}
.progress-bar{height:4px;background:#e2e8f0;border-radius:2px;margin-bottom:1.25rem;overflow:hidden}
.progress-fill{height:100%;background:#2563eb;border-radius:2px;transition:width 0.3s}
.section-count{font-size:12px;color:#64748b;text-align:right;margin-bottom:0.5rem}
.divider{height:1px;background:#e2e8f0;margin:1rem 0}
.tag-blue{display:inline-block;background:#eff6ff;color:#2563eb;border:1px solid #bfdbfe;border-radius:4px;font-size:11px;padding:2px 7px;margin-left:6px}
.tag-yellow{display:inline-block;background:#fefce8;color:#a16207;border:1px solid #fef08a;border-radius:4px;font-size:11px;padding:2px 7px}
.highlight-box{background:#f0fdf4;border:1px solid #bbf7d0;border-radius:6px;padding:10px 12px;font-size:12px;color:#166534;margin-top:0.75rem}
.page{display:none}
.page.active{display:block}
</style>
</head>
<body>

<div class="form-wrap">
  <div class="form-header">
    <h1>Indian SME Survey — Supply Chain Readiness and EU Export Opportunities under the 2026 EU-India FTA</h1>
    <p>Academic research at BBW Hochschule Berlin, Germany.<p>
      Takes 5–7 minutes and all answers are completely anonymous.<p>
      <p>Supervised by Prof. Tilman Eichstädt and Prof. Dr. Gebhard Hafer.</p>
    <div class="email-badge">
      📧 Responses sent to: 233412@edu.bbw-hochschule.de
    </div>
  </div>

  <div class="progress-bar"><div class="progress-fill" id="prog" style="width:12%"></div></div>
  <div class="section-count" id="pg-count">Section 1 of 9</div>

  <!-- FORM WRAPPER START -->
  <form id="surveyForm" onsubmit="event.preventDefault();">

    <!-- PAGE 1: Section A -->
    <div class="page active" id="p1">
      <div class="section-card">
        <div class="section-title"><div class="dot"></div>Section A — Your business</div>

        <div class="q-block">
          <div class="q-label">A1. What is your primary product category? <span class="req">*</span></div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="A1_Product_Category" value="Textiles and apparel"> <div><div class="opt-text">Textiles and apparel</div><div class="opt-sub">handloom, block print, embroidery, garments</div></div></label>
            <label class="opt"><input type="radio" name="A1_Product_Category" value="Handicrafts"> <div><div class="opt-text">Handicrafts</div><div class="opt-sub">wood, brass, silver, ceramic, glass, cane, bamboo</div></div></label>
            <label class="opt"><input type="radio" name="A1_Product_Category" value="Ayurveda and wellness products"> <div><div class="opt-text">Ayurveda and wellness products</div><div class="opt-sub">herbs, oils, supplements, skincare</div></div></label>
            <label class="opt"><input type="radio" name="A1_Product_Category" value="Leather goods"> <div><div class="opt-text">Leather goods</div><div class="opt-sub">bags, wallets, footwear, accessories</div></div></label>
            <label class="opt"><input type="radio" name="A1_Product_Category" value="Home décor and furnishings"> <div><div class="opt-text">Home décor and furnishings</div><div class="opt-sub">cushions, carpets, lamps, wall art</div></div></label>
            <label class="opt"><input type="radio" name="A1_Product_Category" value="Jewellery and accessories"> <div><div class="opt-text">Jewellery and accessories</div><div class="opt-sub">silver, gold, semi-precious stones</div></div></label>
            <label class="opt"><input type="radio" name="A1_Product_Category" value="Perfumes and attars"> <div><div class="opt-text">Perfumes and attars</div><div class="opt-sub">traditional Indian fragrances</div></div></label>
            <label class="opt"><input type="radio" name="A1_Product_Category" value="Other"> <div><div class="opt-text">Other</div></div></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">A2. Where is your business primarily located? <span class="req">*</span></div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="A2_Location" value="Surat, Gujarat"><span class="opt-text">Surat, Gujarat</span></label>
            <label class="opt"><input type="radio" name="A2_Location" value="Ahmedabad, Gujarat"><span class="opt-text">Ahmedabad, Gujarat</span></label>
            <label class="opt"><input type="radio" name="A2_Location" value="Jaipur, Rajasthan"><span class="opt-text">Jaipur, Rajasthan</span></label>
            <label class="opt"><input type="radio" name="A2_Location" value="Kanpur, Uttar Pradesh"><span class="opt-text">Kanpur, Uttar Pradesh</span></label>
            <label class="opt"><input type="radio" name="A2_Location" value="Varanasi, Uttar Pradesh"><span class="opt-text">Varanasi, Uttar Pradesh</span></label>
            <label class="opt"><input type="radio" name="A2_Location" value="Moradabad, Uttar Pradesh"><span class="opt-text">Moradabad, Uttar Pradesh</span></label>
            <label class="opt"><input type="radio" name="A2_Location" value="Kannauj, Uttar Pradesh"><span class="opt-text">Kannauj, Uttar Pradesh</span></label>
            <label class="opt"><input type="radio" name="A2_Location" value="Delhi NCR"><span class="opt-text">Delhi NCR</span></label>
            <label class="opt"><input type="radio" name="A2_Location" value="Mumbai, Maharashtra"><span class="opt-text">Mumbai, Maharashtra</span></label>
            <label class="opt"><input type="radio" name="A2_Location" value="Other"><span class="opt-text">Other</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">A3. Business size? <span class="req">*</span></div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="A3_Business_Size" value="Micro enterprise (< ₹5 cr)"><div><div class="opt-text">Micro enterprise</div><div class="opt-sub">annual turnover below ₹5 crore</div></div></label>
            <label class="opt"><input type="radio" name="A3_Business_Size" value="Small enterprise (₹5 - ₹50 cr)"><div><div class="opt-text">Small enterprise</div><div class="opt-sub">₹5 crore to ₹50 crore</div></div></label>
            <label class="opt"><input type="radio" name="A3_Business_Size" value="Medium enterprise (₹50 - ₹250 cr)"><div><div class="opt-text">Medium enterprise</div><div class="opt-sub">₹50 crore to ₹250 crore</div></div></label>
            <label class="opt"><input type="radio" name="A3_Business_Size" value="Unregistered / Prefer not to say"><div><div class="opt-text">Not formally registered / prefer not to say</div></div></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">A4. How many years has your business been operating? <span class="req">*</span></div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="A4_Years_Operating" value="Less than 2 years"><span class="opt-text">Less than 2 years</span></label>
            <label class="opt"><input type="radio" name="A4_Years_Operating" value="2 to 5 years"><span class="opt-text">2 to 5 years</span></label>
            <label class="opt"><input type="radio" name="A4_Years_Operating" value="6 to 10 years"><span class="opt-text">6 to 10 years</span></label>
            <label class="opt"><input type="radio" name="A4_Years_Operating" value="11 to 20 years"><span class="opt-text">11 to 20 years</span></label>
            <label class="opt"><input type="radio" name="A4_Years_Operating" value="More than 20 years"><span class="opt-text">More than 20 years</span></label>
          </div>
        </div>
      </div>
      <div class="nav-row">
        <div></div>
        <button class="btn btn-primary" type="button" onclick="go(2)">Next →</button>
      </div>
    </div>

    <!-- PAGE 2: Section B -->
    <div class="page" id="p2">
      <div class="section-card">
        <div class="section-title"><div class="dot"></div>Section B — Your export experience</div>

        <div class="q-block">
          <div class="q-label">B1. Does your business currently export products outside India? <span class="req">*</span></div>
          <div class="skip-note">Your answer here determines which sections you see next. Non-exporters skip to Section C.</div>
          <div class="opt-list" style="margin-top:8px">
            <label class="opt"><input type="radio" name="B1_Currently_Export" value="Yes - regularly"><span class="opt-text">Yes and we export regularly (multiple times per year)</span></label>
            <label class="opt"><input type="radio" name="B1_Currently_Export" value="Yes - occasionally"><span class="opt-text">Yes and we export occasionally (once or twice per year)</span></label>
            <label class="opt"><input type="radio" name="B1_Currently_Export" value="No - actively planning"><span class="opt-text">No but we are actively planning to start exporting</span></label>
            <label class="opt"><input type="radio" name="B1_Currently_Export" value="No - not considered"><span class="opt-text">No and we have not yet considered exporting</span><span class="tag-yellow">→ skips to Section C</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">B2. Which international markets do you currently sell to?</div>
          <div class="q-hint">Select all that apply</div>
          <div class="opt-list">
            <label class="opt"><input type="checkbox" name="B2_Markets[]" value="Germany"><span class="opt-text">Germany</span></label>
            <label class="opt"><input type="checkbox" name="B2_Markets[]" value="France"><span class="opt-text">France</span></label>
            <label class="opt"><input type="checkbox" name="B2_Markets[]" value="Netherlands"><span class="opt-text">Netherlands</span></label>
            <label class="opt"><input type="checkbox" name="B2_Markets[]" value="Sweden/Austria/Other EU"><span class="opt-text">Sweden / Austria / other EU</span></label>
            <label class="opt"><input type="checkbox" name="B2_Markets[]" value="United Kingdom"><span class="opt-text">United Kingdom</span></label>
            <label class="opt"><input type="checkbox" name="B2_Markets[]" value="United States"><span class="opt-text">United States</span></label>
            <label class="opt"><input type="checkbox" name="B2_Markets[]" value="UAE and Middle East"><span class="opt-text">UAE and Middle East</span></label>
            <label class="opt"><input type="checkbox" name="B2_Markets[]" value="Do not export"><span class="opt-text">We do not currently export</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">B3. What percentage of your annual revenue comes from exports?</div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="B3_Export_Revenue_Pct" value="1% to 10%"><span class="opt-text">1% to 10%</span></label>
            <label class="opt"><input type="radio" name="B3_Export_Revenue_Pct" value="11% to 25%"><span class="opt-text">11% to 25%</span></label>
            <label class="opt"><input type="radio" name="B3_Export_Revenue_Pct" value="26% to 50%"><span class="opt-text">26% to 50%</span></label>
            <label class="opt"><input type="radio" name="B3_Export_Revenue_Pct" value="More than 50%"><span class="opt-text">More than 50%</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">B4. Primary channel for reaching international customers?</div>
          <div class="q-hint">Select all that apply</div>
          <div class="opt-list">
            <label class="opt"><input type="checkbox" name="B4_Export_Channels[]" value="Amazon Global Selling"><span class="opt-text">Amazon Global Selling</span></label>
            <label class="opt"><input type="checkbox" name="B4_Export_Channels[]" value="Etsy"><span class="opt-text">Etsy</span></label>
            <label class="opt"><input type="checkbox" name="B4_Export_Channels[]" value="Own website"><span class="opt-text">Our own website</span></label>
            <label class="opt"><input type="checkbox" name="B4_Export_Channels[]" value="Export agent / trading house"><span class="opt-text">Export agent or trading house</span></label>
            <label class="opt"><input type="checkbox" name="B4_Export_Channels[]" value="Direct B2B buyer"><span class="opt-text">Direct B2B buyer relationship</span></label>
            <label class="opt"><input type="checkbox" name="B4_Export_Channels[]" value="Social Media"><span class="opt-text">Social media (Instagram, WhatsApp Business)</span></label>
            <label class="opt"><input type="checkbox" name="B4_Export_Channels[]" value="Government scheme"><span class="opt-text">Government scheme (FIEO, India Post)</span></label>
          </div>
        </div>
      </div>
      <div class="nav-row">
        <button class="btn" type="button" onclick="go(1)">← Back</button>
        <button class="btn btn-primary" type="button" onclick="go(3)">Next →</button>
      </div>
    </div>

    <!-- PAGE 3: Section C -->
    <div class="page" id="p3">
      <div class="section-card">
        <div class="section-title"><div class="dot"></div>Section C — FTA awareness and opportunity <span class="tag-blue">All respondents</span></div>

        <div class="q-block">
          <div class="q-label">C1. Were you aware that India and the EU signed a Free Trade Agreement on 27 January 2026? <span class="req">*</span></div>
          <div class="q-hint">An FTA is a deal that removes or reduces import taxes between two countries — making it cheaper to trade.</div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="C1_FTA_Awareness" value="Fully aware"><span class="opt-text">Fully aware and I have been following this closely</span></label>
            <label class="opt"><input type="radio" name="C1_FTA_Awareness" value="Somewhat aware"><span class="opt-text">Somewhat aware and I had heard something about it</span></label>
            <label class="opt"><input type="radio" name="C1_FTA_Awareness" value="First time learning"><span class="opt-text">I am learning about this for the first time from this survey</span></label>
            <label class="opt"><input type="radio" name="C1_FTA_Awareness" value="Not aware / Unfamiliar"><span class="opt-text">I was not aware and am not familiar with what an FTA means</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">C2. How much do you think the 2026 EU-India FTA will benefit your specific products? <span class="req">*</span></div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="C2_Expected_Benefit" value="Very significantly"><span class="opt-text">Very significantly and my products will be much more competitive in EU markets</span></label>
            <label class="opt"><input type="radio" name="C2_Expected_Benefit" value="Moderately"><span class="opt-text">Moderately and some improvement expected</span></label>
            <label class="opt"><input type="radio" name="C2_Expected_Benefit" value="Slightly"><span class="opt-text">Slightly but marginal impact for my category</span></label>
            <label class="opt"><input type="radio" name="C2_Expected_Benefit" value="Not at all"><span class="opt-text">Not at all; this agreement is unlikely to help my products</span></label>
            <label class="opt"><input type="radio" name="C2_Expected_Benefit" value="Not enough info"><span class="opt-text">I do not have enough information to judge</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">C3. What do you see as the biggest remaining barriers to selling in EU markets? <span class="req">*</span></div>
          <div class="q-hint">Select your top three</div>
          <div class="opt-list">
            <label class="opt"><input type="checkbox" name="C3_Barriers[]" value="EU Safety & Quality Regs"><span class="opt-text">EU safety and quality regulations</span></label>
            <label class="opt"><input type="checkbox" name="C3_Barriers[]" value="High Shipping Costs"><span class="opt-text">High international shipping and logistics costs</span></label>
            <label class="opt"><input type="checkbox" name="C3_Barriers[]" value="No EU Buyer Relationships"><span class="opt-text">No established relationships with European buyers</span></label>
            <label class="opt"><input type="checkbox" name="C3_Barriers[]" value="Packaging Standards"><span class="opt-text">Packaging not meeting EU standards</span></label>
            <label class="opt"><input type="checkbox" name="C3_Barriers[]" value="Language Barriers"><span class="opt-text">Language and communication barriers</span></label>
            <label class="opt"><input type="checkbox" name="C3_Barriers[]" value="Payment Issues"><span class="opt-text">Difficulty receiving international payments</span></label>
            <label class="opt"><input type="checkbox" name="C3_Barriers[]" value="Consumer Preference Knowledge"><span class="opt-text">No knowledge of EU consumer preferences</span></label>
            <label class="opt"><input type="checkbox" name="C3_Barriers[]" value="Managing Returns"><span class="opt-text">Managing returns from European customers</span></label>
            <label class="opt"><input type="checkbox" name="C3_Barriers[]" value="Customs & Tax Docs"><span class="opt-text">Customs paperwork and import tax documentation</span></label>
          </div>
        </div>
      </div>
      <div class="nav-row">
        <button class="btn" type="button" onclick="go(2)">← Back</button>
        <button class="btn btn-primary" type="button" onclick="go(4)">Next →</button>
      </div>
    </div>

    <!-- PAGE 4: Section D -->
    <div class="page" id="p4">
      <div class="section-card">
        <div class="section-title"><div class="dot"></div>Section D — Regulatory readiness <span class="tag-blue">SCRI dimension 1</span></div>
        <p style="font-size:12px;color:#64748b;margin-bottom:1rem">Rate 1 = no knowledge or capability → 5 = fully compliant and operational</p>

        <div class="q-block">
          <div class="q-label">D1. I have an active Importer Exporter Code (IEC)</div>
          <div class="q-hint">The IEC is a 10-digit government number from DGFT that is required before any business can legally export from India.</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="D1_IEC_Code" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="D1_IEC_Code" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="D1_IEC_Code" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="D1_IEC_Code" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="D1_IEC_Code" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">D2. I understand GST zero-rating on exported goods and can claim refunds</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="D2_GST_Zero_Rating" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="D2_GST_Zero_Rating" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="D2_GST_Zero_Rating" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="D2_GST_Zero_Rating" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="D2_GST_Zero_Rating" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">D3. I am aware of EU safety regulations for my product category</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="D3_EU_Safety_Regs" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="D3_EU_Safety_Regs" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="D3_EU_Safety_Regs" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="D3_EU_Safety_Regs" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="D3_EU_Safety_Regs" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">D4. I can prepare correct EU export documents</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="D4_Export_Docs" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="D4_Export_Docs" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="D4_Export_Docs" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="D4_Export_Docs" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="D4_Export_Docs" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">D5. I understand the EU VAT portal for small online orders (IOSS)</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="D5_EU_IOSS_VAT" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="D5_EU_IOSS_VAT" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="D5_EU_IOSS_VAT" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="D5_EU_IOSS_VAT" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="D5_EU_IOSS_VAT" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">D6. My products hold international quality or sustainability certifications</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="D6_Certifications" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="D6_Certifications" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="D6_Certifications" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="D6_Certifications" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="D6_Certifications" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">D7. Which EU requirement feels most confusing? <span style="font-weight:400;color:#64748b">(optional)</span></div>
          <textarea class="text-field" name="D7_Confusing_Requirements" rows="2" placeholder="You can write in English or Hindi — e.g. 'REACH testing is confusing for our textile dyes'"></textarea>
        </div>
      </div>
      <div class="nav-row">
        <button class="btn" type="button" onclick="go(3)">← Back</button>
        <button class="btn btn-primary" type="button" onclick="go(5)">Next →</button>
      </div>
    </div>

    <!-- PAGE 5: Section E -->
    <div class="page" id="p5">
      <div class="section-card">
        <div class="section-title"><div class="dot"></div>Section E — Logistics readiness <span class="tag-blue">SCRI dimension 2</span></div>
        <p style="font-size:12px;color:#64748b;margin-bottom:1rem">1 = major challenge or no capability → 5 = fully capable, no significant difficulty</p>

        <div class="q-block">
          <div class="q-label">E1. My product packaging meets international export standards</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="E1_Packaging" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="E1_Packaging" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="E1_Packaging" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="E1_Packaging" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="E1_Packaging" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">E2. I have reliable domestic courier access to an international airport or port</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="E2_Courier_Access" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="E2_Courier_Access" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="E2_Courier_Access" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="E2_Courier_Access" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="E2_Courier_Access" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">E3. I understand air freight vs sea freight and can make informed decisions</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="E3_Freight_Knowledge" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="E3_Freight_Knowledge" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="E3_Freight_Knowledge" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="E3_Freight_Knowledge" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="E3_Freight_Knowledge" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">E4. I can fulfil large orders with consistent quality</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="E4_Quality_Capacity" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="E4_Quality_Capacity" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="E4_Quality_Capacity" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="E4_Quality_Capacity" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="E4_Quality_Capacity" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">E5. I have a clear process for handling international returns</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="E5_Returns_Process" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="E5_Returns_Process" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="E5_Returns_Process" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="E5_Returns_Process" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="E5_Returns_Process" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">E6. I have access to cargo insurance for international shipments</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="E6_Cargo_Insurance" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="E6_Cargo_Insurance" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="E6_Cargo_Insurance" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="E6_Cargo_Insurance" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="E6_Cargo_Insurance" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">E7. Approximate international shipping cost per kg?</div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="E7_Shipping_Cost_Per_Kg" value="Never shipped - Don't know"><span class="opt-text">I have never shipped internationally and I don't know this cost</span></label>
            <label class="opt"><input type="radio" name="E7_Shipping_Cost_Per_Kg" value="Below ₹300 per kg"><span class="opt-text">Below ₹300 per kg</span></label>
            <label class="opt"><input type="radio" name="E7_Shipping_Cost_Per_Kg" value="₹300 to ₹600 per kg"><span class="opt-text">₹300 to ₹600 per kg</span></label>
            <label class="opt"><input type="radio" name="E7_Shipping_Cost_Per_Kg" value="₹600 to ₹1,000 per kg"><span class="opt-text">₹600 to ₹1,000 per kg</span></label>
            <label class="opt"><input type="radio" name="E7_Shipping_Cost_Per_Kg" value="Above ₹1,000 per kg"><span class="opt-text">Above ₹1,000 per kg</span></label>
            <label class="opt"><input type="radio" name="E7_Shipping_Cost_Per_Kg" value="Freight Forwarder (Total Fee)"><span class="opt-text">I use a freight forwarder where I pay total shipment fee, not per kg</span></label>
            <label class="opt"><input type="radio" name="E7_Shipping_Cost_Per_Kg" value="FOB/Ex-Works terms"><span class="opt-text">We sell on FOB / Ex-Works / CIF terms</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">E8. Days for goods to reach a customer in Germany or France after dispatch?</div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="E8_Delivery_Days" value="Not shipped to Europe"><span class="opt-text">I have not shipped to Europe</span></label>
            <label class="opt"><input type="radio" name="E8_Delivery_Days" value="Less than 10 days"><span class="opt-text">Less than 10 days</span></label>
            <label class="opt"><input type="radio" name="E8_Delivery_Days" value="10 to 15 days"><span class="opt-text">10 to 15 days</span></label>
            <label class="opt"><input type="radio" name="E8_Delivery_Days" value="16 to 25 days"><span class="opt-text">16 to 25 days</span></label>
            <label class="opt"><input type="radio" name="E8_Delivery_Days" value="More than 25 days"><span class="opt-text">More than 25 days</span></label>
            <label class="opt"><input type="radio" name="E8_Delivery_Days" value="Very inconsistent"><span class="opt-text">Very inconsistent and varies significantly on freight</span></label>
            <label class="opt"><input type="radio" name="E8_Delivery_Days" value="FOB/Ex-Works terms"><span class="opt-text">We sell on FOB / Ex-Works / CIF terms</span></label>
          </div>
        </div>
      </div>
      <div class="nav-row">
        <button class="btn" type="button" onclick="go(4)">← Back</button>
        <button class="btn btn-primary" type="button" onclick="go(6)">Next →</button>
      </div>
    </div>

    <!-- PAGE 6: Section F -->
    <div class="page" id="p6">
      <div class="section-card">
        <div class="section-title"><div class="dot"></div>Section F — Digital readiness <span class="tag-blue">SCRI dimension 3</span></div>

        <div class="q-block">
          <div class="q-label">F1. Online presence targeting international buyers</div>
          <div class="q-hint">Select all that apply</div>
          <div class="opt-list">
            <label class="opt"><input type="checkbox" name="F1_Online_Presence[]" value="English Website"><span class="opt-text">Website in English accessible internationally</span></label>
            <label class="opt"><input type="checkbox" name="F1_Online_Presence[]" value="Amazon Global Selling"><span class="opt-text">Active listing on Amazon Global Selling</span></label>
            <label class="opt"><input type="checkbox" name="F1_Online_Presence[]" value="Etsy"><span class="opt-text">Active shop on Etsy</span></label>
            <label class="opt"><input type="checkbox" name="F1_Online_Presence[]" value="LinkedIn"><span class="opt-text">LinkedIn profile for international outreach</span></label>
            <label class="opt"><input type="checkbox" name="F1_Online_Presence[]" value="Instagram"><span class="opt-text">Instagram account for international customers</span></label>
            <label class="opt"><input type="checkbox" name="F1_Online_Presence[]" value="WhatsApp Business"><span class="opt-text">WhatsApp Business for international orders</span></label>
            <label class="opt"><input type="checkbox" name="F1_Online_Presence[]" value="No Online Presence"><span class="opt-text">No international online presence currently</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">F2. My product photography and listings can compete on international platforms</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="F2_Photography_Quality" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="F2_Photography_Quality" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="F2_Photography_Quality" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="F2_Photography_Quality" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="F2_Photography_Quality" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">F3. I can communicate effectively with international buyers in written English</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="F3_English_Communication" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="F3_English_Communication" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="F3_English_Communication" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="F3_English_Communication" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="F3_English_Communication" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">F4. I can receive international payments in EUR / USD / GBP</div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="F4_International_Payments" value="PayPal"><span class="opt-text">Yes — through PayPal</span></label>
            <label class="opt"><input type="radio" name="F4_International_Payments" value="Payoneer"><span class="opt-text">Yes — through Payoneer</span></label>
            <label class="opt"><input type="radio" name="F4_International_Payments" value="Wise"><span class="opt-text">Yes — through Wise (formerly TransferWise)</span></label>
            <label class="opt"><input type="radio" name="F4_International_Payments" value="SWIFT Transfer"><span class="opt-text">Yes — through SWIFT international bank transfer</span></label>
            <label class="opt"><input type="radio" name="F4_International_Payments" value="Amazon Global Selling"><span class="opt-text">Yes — through Amazon Global Selling (pays in INR)</span></label>
            <label class="opt"><input type="radio" name="F4_International_Payments" value="INR Only"><span class="opt-text">No — I can only receive INR through Indian bank accounts</span></label>
            <label class="opt"><input type="radio" name="F4_International_Payments" value="Not sure"><span class="opt-text">I am not sure how to receive international payments</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">F5. I use digital tools for inventory management or order tracking</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="F5_Digital_Inventory_Tools" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="F5_Digital_Inventory_Tools" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="F5_Digital_Inventory_Tools" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="F5_Digital_Inventory_Tools" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="F5_Digital_Inventory_Tools" value="5"><span>5</span></label>
          </div>
        </div>
      </div>
      <div class="nav-row">
        <button class="btn" type="button" onclick="go(5)">← Back</button>
        <button class="btn btn-primary" type="button" onclick="go(7)">Next →</button>
      </div>
    </div>

    <!-- PAGE 7: Section G -->
    <div class="page" id="p7">
      <div class="section-card">
        <div class="section-title"><div class="dot"></div>Section G — Financial readiness <span class="tag-blue">SCRI dimension 4</span></div>

        <div class="q-block">
          <div class="q-label">G1. I have working capital to fulfil a large order before receiving payment</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="G1_Working_Capital" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="G1_Working_Capital" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="G1_Working_Capital" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="G1_Working_Capital" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="G1_Working_Capital" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">G2. I am aware of government export financing support for Indian MSMEs</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="G2_Export_Financing_Awareness" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="G2_Export_Financing_Awareness" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="G2_Export_Financing_Awareness" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="G2_Export_Financing_Awareness" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="G2_Export_Financing_Awareness" value="5"><span>5</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">G3. Access to formal credit or financing for business growth</div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="G3_Credit_Access" value="Active bank loan"><span class="opt-text">Yes; I have an active bank loan or credit facility</span></label>
            <label class="opt"><input type="radio" name="G3_Credit_Access" value="Approved but not used"><span class="opt-text">Yes; I have been approved but not used it yet</span></label>
            <label class="opt"><input type="radio" name="G3_Credit_Access" value="Applied but rejected/expensive"><span class="opt-text">I have applied but been rejected or found terms too expensive</span></label>
            <label class="opt"><input type="radio" name="G3_Credit_Access" value="Personal/Family savings"><span class="opt-text">I rely on personal savings or family funds</span></label>
            <label class="opt"><input type="radio" name="G3_Credit_Access" value="No need for financing"><span class="opt-text">I currently have no need for external financing</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">G4. I have financial capacity to invest in EU market access requirements</div>
          <div class="likert-dots">
            <label class="l-dot"><input type="radio" name="G4_Investment_Capacity" value="1"><span>1</span></label>
            <label class="l-dot"><input type="radio" name="G4_Investment_Capacity" value="2"><span>2</span></label>
            <label class="l-dot"><input type="radio" name="G4_Investment_Capacity" value="3"><span>3</span></label>
            <label class="l-dot"><input type="radio" name="G4_Investment_Capacity" value="4"><span>4</span></label>
            <label class="l-dot"><input type="radio" name="G4_Investment_Capacity" value="5"><span>5</span></label>
          </div>
        </div>
      </div>
      <div class="nav-row">
        <button class="btn" type="button" onclick="go(6)">← Back</button>
        <button class="btn btn-primary" type="button" onclick="go(8)">Next →</button>
      </div>
    </div>

    <!-- PAGE 8: Section H -->
    <div class="page" id="p8">
      <div class="section-card">
        <div class="section-title"><div class="dot"></div>Section H — Infrastructure needs and platform interest <span class="tag-blue">All respondents</span></div>

        <div class="q-block">
          <div class="q-label">H1. Which support services would be most valuable for accessing EU markets?</div>
          <div class="q-hint">Select your top three</div>
          <div class="opt-list">
            <label class="opt"><input type="checkbox" name="H1_Support_Services[]" value="Collection Warehouse in India"><span class="opt-text">A collection warehouse in India that handles export paperwork, EU customs compliance, and shipping</span></label>
            <label class="opt"><input type="checkbox" name="H1_Support_Services[]" value="Shared Freight Rates"><span class="opt-text">Shared freight where combining my small shipment with other sellers for cheaper rates</span></label>
            <label class="opt"><input type="checkbox" name="H1_Support_Services[]" value="EU Testing & Certification Help"><span class="opt-text">Help getting products tested and certified for EU safety standards</span></label>
            <label class="opt"><input type="checkbox" name="H1_Support_Services[]" value="Photography & EU Listing Creation"><span class="opt-text">Professional product photography and EU listing creation</span></label>
            <label class="opt"><input type="checkbox" name="H1_Support_Services[]" value="Simple EUR Payments"><span class="opt-text">Simple way to receive international payments in euros at low cost</span></label>
            <label class="opt"><input type="checkbox" name="H1_Support_Services[]" value="EU Fulfillment Warehouse"><span class="opt-text">A warehouse in Europe for faster EU delivery and returns</span></label>
            <label class="opt"><input type="checkbox" name="H1_Support_Services[]" value="EU Buyer Introductions"><span class="opt-text">Introduction to verified European buyers</span></label>
            <label class="opt"><input type="checkbox" name="H1_Support_Services[]" value="Export Order Loans"><span class="opt-text">Loans or advance payment for export orders</span></label>
            <label class="opt"><input type="checkbox" name="H1_Support_Services[]" value="Simple EU Regs Training"><span class="opt-text">Simple training (Hindi and English) on EU regulations step by step</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">H2. How interested would you be in a platform where you ship products to one India hub and it handles everything?</div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="H2_Hub_Platform_Interest" value="Very interested"><span class="opt-text">Very interested and I would register as soon as it is available</span></label>
            <label class="opt"><input type="radio" name="H2_Hub_Platform_Interest" value="Interested (Fee dependent)"><span class="opt-text">Interested and I would want to know more about fees first</span></label>
            <label class="opt"><input type="radio" name="H2_Hub_Platform_Interest" value="Neutral"><span class="opt-text">Neutral and depends entirely on the commission</span></label>
            <label class="opt"><input type="radio" name="H2_Hub_Platform_Interest" value="Not very interested"><span class="opt-text">Not very interested because I prefer to control my own export process</span></label>
            <label class="opt"><input type="radio" name="H2_Hub_Platform_Interest" value="Not interested at all"><span class="opt-text">Not interested at all</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">H3. Maximum commission you would accept for such a platform?</div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="H3_Max_Commission" value="Below 10%"><span class="opt-text">Below 10%</span></label>
            <label class="opt"><input type="radio" name="H3_Max_Commission" value="10% to 14%"><span class="opt-text">10% to 14%</span></label>
            <label class="opt"><input type="radio" name="H3_Max_Commission" value="15% to 18%"><span class="opt-text">15% to 18%</span></label>
            <label class="opt"><input type="radio" name="H3_Max_Commission" value="19% to 22%"><span class="opt-text">19% to 22%</span></label>
            <label class="opt"><input type="radio" name="H3_Max_Commission" value="Above 22%"><span class="opt-text">Above 22% if it truly handles everything</span></label>
            <label class="opt"><input type="radio" name="H3_Max_Commission" value="Would not use"><span class="opt-text">I would not use such a platform at any commission level</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">H4. The single biggest thing that would help your business reach European customers?</div>
          <textarea class="text-field" name="H4_Single_Biggest_Need" rows="2" maxlength="200" placeholder="e.g. 'If someone could handle paperwork and shipping, I could focus on production'"></textarea>
        </div>
      </div>
      <div class="nav-row">
        <button class="btn" type="button" onclick="go(7)">← Back</button>
        <button class="btn btn-primary" type="button" onclick="go(9)">Next →</button>
      </div>
    </div>

    <!-- PAGE 9: Section I + Submit -->
    <div class="page" id="p9">
      <div class="section-card">
        <div class="section-title"><div class="dot"></div>Section I — Optional contact details</div>

        <div class="q-block">
          <div class="q-label">I1. Would you be open to a short follow-up conversation (30 minutes)?</div>
          <div class="opt-list">
            <label class="opt"><input type="radio" name="I1_FollowUp_Consent" value="Yes"><span class="opt-text">Yes — please contact me</span></label>
            <label class="opt"><input type="radio" name="I1_FollowUp_Consent" value="Maybe"><span class="opt-text">Maybe — send more information first</span></label>
            <label class="opt"><input type="radio" name="I1_FollowUp_Consent" value="No"><span class="opt-text">No — my survey response is my full contribution</span></label>
          </div>
        </div>

        <div class="divider"></div>

        <div class="q-block">
          <div class="q-label">If yes, please share your contact details (optional)</div>
          <div style="display:flex;flex-direction:column;gap:8px">
            <input class="text-field" name="I2_Contact_Name" placeholder="Name">
            <input class="text-field" name="I2_Enterprise_Name" placeholder="Enterprise Name">
            <input class="text-field" name="I2_Contact_WhatsApp" placeholder="WhatsApp number">
            <input class="text-field" name="I2_Contact_BestTime" placeholder="Best time to reach you">
          </div>
        </div>

        <div class="divider"></div>

        <div class="highlight-box">
          ✓ Responses will be sent to <strong>233412@edu.bbw-hochschule.de</strong>. Data is stored securely and used solely for academic research at BBW Hochschule Berlin.
        </div>
      </div>

      <div class="nav-row">
        <button class="btn" type="button" onclick="go(8)">← Back</button>
        <button class="btn btn-primary" id="submitBtn" type="button" onclick="submitForm()">Submit survey →</button>
      </div>
    </div>

  </form>
  <!-- FORM WRAPPER END -->

</div>

<script>
const pages = 9;
const labels = ['Section A','Section B','Section C','Section D','Section E','Section F','Section G','Section H','Section I'];

function go(n) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('p' + n).classList.add('active');
  document.getElementById('prog').style.width = Math.round((n / pages) * 100) + '%';
  document.getElementById('pg-count').textContent = labels[n - 1] + ' — ' + n + ' of ' + pages;
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function submitForm() {
  const form = document.getElementById('surveyForm');
  const formData = new FormData(form);
  
  // Format Form Data into clean Object
  const formObject = {};
  formData.forEach((value, key) => {
    if (formObject[key]) {
      if (!Array.isArray(formObject[key])) {
        formObject[key] = [formObject[key]];
      }
      formObject[key].push(value);
    } else {
      formObject[key] = value;
    }
  });

  const submitBtn = document.getElementById('submitBtn');
  const originalBtnText = submitBtn.textContent;
  submitBtn.textContent = "Sending... Please wait";
  submitBtn.disabled = true;

  // Background fetch to FormSubmit
  fetch("https://formsubmit.co/ajax/233412@edu.bbw-hochschule.de", {
    method: "POST",
    headers: { 
      'Content-Type': 'application/json',
      'Accept': 'application/json'
    },
    body: JSON.stringify(formObject)
  })
  .then(response => {
    if (response.ok) {
      document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
      const wrap = document.querySelector('.form-wrap');
      wrap.innerHTML = `
        <div style="text-align:center;padding:3rem 1rem">
          <div style="width:56px;height:56px;border-radius:50%;background:#dcfce7;display:flex;align-items:center;justify-content:center;margin:0 auto 1rem">
            <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#166534" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
          </div>
          <h2 style="font-size:18px;font-weight:600;color:#0f172a;margin-bottom:0.5rem">Thank you for completing the survey</h2>
          <p style="font-size:13px;color:#475569;margin-bottom:1.5rem">Your response has been recorded and sent to <strong>233412@edu.bbw-hochschule.de</strong>.</p>
          <p style="font-size:12px;color:#64748b">Vasu Sitapara · MSc Logistics and Supply Chain Management · BBW Hochschule Berlin</p>
        </div>`;
    } else {
      throw new Error("Form submission failed.");
    }
  })
  .catch(error => {
    alert("An error occurred while submitting your response. Please check your connection and try again.");
    submitBtn.textContent = originalBtnText;
    submitBtn.disabled = false;
    console.error(error);
  });
}
</script>

</body>
</html>
