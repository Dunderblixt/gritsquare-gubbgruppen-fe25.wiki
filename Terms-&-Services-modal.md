# Terms & Services modal  
Created by: Zarak

**ternsConditions.js:**  

document.addEventListener('DOMContentLoaded', function() {
  const termsModal = document.getElementById('termsModal');
  const acceptTermsBtn = document.getElementById('acceptTermsBtn');
  const declineTermsBtn = document.getElementById('declineTermsBtn');
  const declineBtn = document.getElementById('declineBtn');
  const agreeCheckbox = document.getElementById('agreeCheckbox');
  
  const TERMS_ACCEPTED_KEY = 'gubbChat_termsAccepted';

  function hasUserAcceptedTerms() {
    return localStorage.getItem(TERMS_ACCEPTED_KEY) === 'true';
  }

  function showTermsModal() {
    if (termsModal) {
      termsModal.classList.remove('hidden');
    }
  }

  function hideTermsModal() {
    if (termsModal) {
      termsModal.classList.add('hidden');
    }
  }

  function acceptTerms() {
    localStorage.setItem(TERMS_ACCEPTED_KEY, 'true');
    hideTermsModal();
  }

  function declineTerms() {
    hideTermsModal();
  }

  if (!hasUserAcceptedTerms()) {
    showTermsModal();
  } else {
    hideTermsModal();
  }

  
  if (agreeCheckbox) {
    agreeCheckbox.addEventListener('change', function() {
      acceptTermsBtn.disabled = !this.checked;
    });
  }

  if (acceptTermsBtn) {
    acceptTermsBtn.addEventListener('click', acceptTerms);
  }

  if (declineTermsBtn) {
    declineTermsBtn.addEventListener('click', declineTerms);
  }

  if (declineBtn) {
    declineBtn.addEventListener('click', declineTerms);
  }
});
