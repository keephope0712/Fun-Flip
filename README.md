# Fun-Flip
BaseFun Flip
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract BaseFunFlip {
    address public owner;
    uint256 public minBet = 0.0005 ether;
    uint256 public rewardMultiplier = 2;
    
    uint256 public totalPrizePool;
    uint256 public totalPlays;
    
    event GamePlayed(address player, bool isHeads, bool won, uint256 betAmount, uint256 winAmount);
    event PrizePoolIncreased(uint256 amount);
    
    constructor() {
        owner = msg.sender;
    }
    
    function flip(bool _isHeads) external payable {
        require(msg.value >= minBet, "Bet too small");
        
        totalPlays++;
        uint256 bet = msg.value;
        totalPrizePool += bet;
        
        bytes32 randomHash = keccak256(abi.encodePacked(
            blockhash(block.number - 1),
            msg.sender,
            block.timestamp,
            totalPlays
        ));
        
        bool resultIsHeads = uint256(randomHash) % 2 == 0;
        bool won = resultIsHeads == _isHeads;
        
        uint256 winAmount = 0;
        
        if (won) {
            winAmount = bet * rewardMultiplier;
            if (winAmount <= totalPrizePool) {
                totalPrizePool -= winAmount;
                payable(msg.sender).transfer(winAmount);
            } else {
                winAmount = bet + totalPrizePool;
                totalPrizePool = 0;
                payable(msg.sender).transfer(winAmount);
            }
        }
        
        emit GamePlayed(msg.sender, _isHeads, won, bet, winAmount);
    }
    
    function setMinBet(uint256 _newMin) external onlyOwner {
        minBet = _newMin;
    }
    
    function setMultiplier(uint256 _newMul) external onlyOwner {
        require(_newMul >= 1 && _newMul <= 5, "Multiplier too high");
        rewardMultiplier = _newMul;
    }
    
    function withdraw(uint256 amount) external onlyOwner {
        require(amount <= address(this).balance, "Insufficient balance");
        payable(owner).transfer(amount);
    }
    
    function emergencyWithdraw() external onlyOwner {
        payable(owner).transfer(address(this).balance);
    }
    
    receive() external payable {
        totalPrizePool += msg.value;
        emit PrizePoolIncreased(msg.value);
    }
    
    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }
    
    function getPrizePool() external view returns (uint256) {
        return totalPrizePool;
    }
}
